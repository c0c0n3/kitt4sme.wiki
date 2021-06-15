So we [made friends](https://github.com/c0c0n3/kitt4sme/blob/master/arch/intro/platform.md) with the Diagnose & Compose KITT4SME [workflow phases](https://github.com/c0c0n3/kitt4sme/blob/master/arch/intro/workflow.md) a while back but RAMP is still a bit of an acquaintance. We've got to get to know RAMP better to understand how it can fit in the KITT4SME workflow, specifically in the Diagnose and Compose phases. Here’s a little plan to get our feet wet:

* Come up with an abstract computation model of Diagnose and Compose.
* Map that model to software by assigning computation responsibilities to components and by defining interfaces among them.
* Define how these components interact to carry out the computation in the abstract model.

Below are some notes that sketch out these points. Don't expect them to be accurate, this is just the tip of the iceberg and we still have loads of work ahead of us before we can call it a day:

* bring in more elements from the user journey & T1.5 to refine the abstract model
* review existing SUPSI & RAMP components
* identify gaps—software we'll have to write
* refine components, interfaces (including shared data models) and interactions in the software model accordingly
* make interactions secure

But we’ve got to start from somewhere, so here goes!


### High-level workflow

Skimming through the factory owner user journey, we can see there’s a quite a bit that needs doing to go from zero to a running an AI kit that provides actual business value.

1. Ask a business owner questions about their factory to put together a company profile with their needs and opportunities for improvement.
2. Use that profile to figure out what AI kits the factory could use. There are some measures of “suitability to business goals” here we use to grade kits—e.g.  grade by cost, accuracy, etc.
3. Present the business owner with the candidate kits and their grades. Typically there’ll be trade-offs between kits—e.g. one kit is cheaper but less accurate than another.
4. The business owner consults with a platform expert to analyse trade-offs and then picks a kit.
5. Let the business owner place an order for that kit.
6. Figure out the deployment instructions for the services that make up the kit.
7. Deploy the services and connect them to the factory.

Surely there’s more to a factory owner’s journey (see work done in T1.5)
and we’ll have to add more details as we go along, but for now this is our design starting point. We’ve already fleshed out [service deployment](https://github.com/c0c0n3/kitt4sme/blob/master/arch/mesh/gitops.md) and [device provisioning](https://github.com/c0c0n3/kitt4sme/blob/master/arch/fw-middleware/provisioning.md) so we won’t talk much about (7). Also, (5) is still sort of up in the air at the moment so we’ll leave it behind for now.

We’re going to analyse this workflow first from an abstract computational standpoint and then we’ll try translating that into a software workflow—which should help see how RAMP and KITT4SME might interact to carry out the workflow in software. Oh, what about the AI dev user journey you may ask? Well, that’s another thing we’re leaving behind but we’ll definitely have to tackle it at some point!


### Computation model

To come up with an abstract computation model, we’re going to think of the above workflow in terms of transformations (functions) among (finite) sets of things we don’t know precisely in all their details but for which we have some kind of idea of what they are. We’ll visualise this computational model as a directed graph where nodes are sets and an arrow f from A to B is a rule (procedure, process, etc.) to transform each input value in A (f’s domain) into exactly one output value in B (f’s codomain). Notice you can take any path in the graph to combine (function composition) multiple transformations into a larger computation. (Technically, the structure we’re talking about is actually a functor from a small category to the category of finite sets, not just a graph.) Anyway, here’s what our computation graph looks like:

[[/images/dia-comp-n-ramp/alg-model.png|Algebraic specification]]


#### Services and kits
There’s a set `Svc` of AI services (or modules to use another term) that are available in the KITT4SME platform. A kit is just a set of services so it is an element of the power set `2^Svc = {subsets of Svc}`. (Let’s leave aside the idea of a kit as a service graph for now. ) There’s a one-to-one correspondence between services in `Svc` and singleton kits in `2^Svc`. In fact, you can turn trivially any service `m` into the platform kit `{m}` made up by just that service. And that’s what the function `s` does. (Technically `s` is a “monomorphism”; the graphical notation for a monomorphism is a fish arrow.)

#### Deployment instructions
Each service comes with a bundle of deployment descriptors that encode the instructions to instantiate that service in the live platform cluster—think Kubernetes resource descriptor or Helm chart. We collect all these deployment descriptors in a set `DeplDesc`. There’s a procedure (function) `dd` that given a deployment descriptor tells you which service it refers to. So if you’ve got a bunch of services, you can pull back along `dd` to figure out their deployment descriptors. That is, we get another transformation (pre-image) `2^dd : 2^Svc ⟶ 2^DeplDesc` for free. This is basically the same as in database land if `Svc` and `DeplDesc` were tables and there was a non-nullable foreign key `svc` in `DeplDesc` pointing to `Svc`. Then e.g. `select * from DeplDesc where svc in (m1, m2)` would be the same as computing `2^dd({m1, m2})`. Notice that given a service `m` there’s always a bundle of deployment descriptors attached to it—i.e. `2^dd(m) ≠ ∅`. (Technically `dd` is an “epimorphism”; the graphical notation for an epimorphism is a shaft with two arrowheads.)

#### Kit suitability to business goals
Earlier on we mentioned we want to be able to measure how suitable a kit is for achieving some business goals. One way to model that is to set up an abstract space `Grade` where there’s a notion of distance (metric) between points. (The technical term for this strange beast is “metric space”; if you haven’t come across it before, pretend it’s an ordinary Euclidean space.)

Now we can think of business goals as points in `Grade`. For example, points could be pairs `(cost, accuracy)` and a business goal could be a cost of €2/hr and 80% accuracy. By the same token, we can map each service in `Svc` to a point in `Grade` by measuring those same qualities (e.g. cost, accuracy, etc.) for each service. Let’s assume we’ve got this map from `Svc` to `Grade` to `rank` each service according to some relevant business qualities.

Since we can measure distances between points in `Grade`, given a business goal `b` (a point in `Grade`) and a service `m`, we can tell how useful `m` would be in achieving `b` by computing how far `rank(m)` is from `b`. But then we can use a similar machinery to set up a grading system for kits. Specifically, we have a map `grade` from `2^Svc` to `Grade` that given any set of services `k` (a subset of `Svc`) computes a point by grading `k` according to some relevant business qualities. The distance between `grade(k)` and `b` measures how suitable `k` is for achieving `b`.

It stands to reason that the two notions of `rank` and `grade` should be the same when considering one service at a time, so we require that `grade ∘ s = rank`. (`∘` is the function composition operator.)

#### Company profiles
To figure out how AI can help, we ask business owners questions about their factories. Let’s call `Questionnaire` the abstract set of all possible Q&A sessions known to man. So each element of `Questionnaire` represents a particular set of questions asked to a business owner and their answers. Each Q&A session is part of a computation that ultimately produces a company profile pinpointing the areas where AI can help the factory. This is a fairly dynamic process involving a probabilistic decision tree (not sure this is actually appropriate?) where at each step the next question to ask gets picked depending on how likely it is to be relevant based on previous answers. Eventually this results in assembling a company profile that is fairly likely to represent actual business needs and goals. (l’m out of my depth here, please help!) Anyway, the bottom line is that there’s a function `profile` that given a `Questionnaire` outputs the most likely company profile, an element of the set `Profile` of all possible company profiles.

Just like we thought of business goals as points in `Grade`, we can stretch our imagination a bit more and think of a profile as determining a region in `Grade`. Any point within that region is a point that’s within an acceptable distance from the profile’s goals. For example, considering cost and accuracy as we did earlier, one profile could determine a rectangular region in `Grade` where points have a cost between €2/hr and €3/hr and an 80%-90% accuracy range. So given a profile, we have a way to tell what’s the corresponding `region` in `Grade`. (Well, sort of. To be sound, `region` should be a function from `Profile` to the topological space `G` you get by bolting the usual metric topology on `Grade` like in the diagram where `g` lifts `Grade` into `G`.)

#### Connecting the dots
So what the heck does all that maths mumbo jumbo have to do with the high-level workflow steps above? Well, the functions we introduced above actually specify, in computational terms, how to carry out the workflow.

First off, `profile` captures the process of asking questions to build a company profile `p`—i.e. step 1. Step 2 involves figuring out what kits are a good match for `p`. To do that, we start by computing `r = region(p)` and then we pull back `r` along the composite map `g ∘ grade`, i.e. we compute `2^(g ∘ grade)(r)` which gives us all the kits `k` such that `grade(k)` is a point in `r`. (Same pre-image trick we explained earlier with a database analogy.) So all together step 2 is the function `2^(g ∘ grade) ∘ region`. Step 3 is trivial: just produce pairs `(k, grade(k))` so the user can tell how a kit `k` fares with respect to `p`’s goals. Finally after the user made their mind up about a specific kit `k`, we go on to step 6 where we figure out the deployment descriptors we’re going to need to instantiate the kit’s services by computing `2^dd(k)` as explained earlier.


### Software components and interaction mechanics

Here’s a feeble stab at turning the abstract computation model into software.

#### Components & responsibilities
* Adaptive Questionnaire: workflow step 1, `profile` function.
* Platform Configurator: steps 2 and 3, `2^(g ∘ grade) ∘ region` function.
* X (RAMP Tools UI?): steps 3 and 5.
* Y (new kit builder component?): step 6, `2^dd` function.

#### Interaction
[[/images/dia-comp-n-ramp/interaction-model.png|Software interaction model]]

#### Extensibility
Here’s how we could add a new service `w`.

1. Service developer provides `rank(w)`.
2. Service developer provides deployment descriptors for `w`.
3. Platform techies validate (1) & (2).
4. `grade` & `dd` get updated.

We could build a DSL to express (1) & (2) programmatically. If we go down this road then we should also write a DSL interpreter to automate (4).
