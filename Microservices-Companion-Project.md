In addition to PMDB, and time permitting, I am planning on adding a companion project that will delve into containerized microservices.  This is still in the planning stages.  There are a lot more considerations than you might first think before beginning a microservices application -- even a small one:

* Will it use a single repository or a repository for each microservice?
* How much cloud integration should it have?
* How will logging be handled?
* How will properties and secret properties be managed?
* How will the services communicate with each other, and how will that interface be managed?

While I would love to just start diving into code on this, initial planning will require some forethought, and I will be completing a separate Angular project prior to this one, in part because the angular project will help isolate the back end services into something that can be more easily converted into microservices.