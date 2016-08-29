# quantum
- [Use cases](https://github.com/Supernomad/quantum/wiki/Use-cases)
- [Theory of operation](https://github.com/Supernomad/quantum/wiki/Theory-of-operation)
- [Configuration](https://github.com/Supernomad/quantum/wiki/Configuration)
- Examples:
  - [Multiple cloud regions](https://github.com/Supernomad/quantum/wiki/Example:-Multiple-cloud-regions)
  - [Multiple cloud regions and a private co location](https://github.com/Supernomad/quantum/wiki/Example:-Multiple-cloud-regions-and-a-private-co-location)
  - [Single cloud region](https://github.com/Supernomad/quantum/wiki/Example:-Single-cloud-region)

## What is quantum?
`quantum` is a software defined network device, designed to create a seamless private network between servers. This network is only be reachable by servers which have been granted access to the data store backend which `quantum` relies on. 

## What is quantum not?
`quantum` is not:

- A service discovery mechanism by itself.
  - There would need to be a DNS component added into the mix to facilitate service discovery
- A vpn
  - A vpn serves the purpose of allowing an individual to access a subset of physical network assets as if the individual were plugged into it. This is fundamentally different than an sdn which serves the purpose of creating a fabric of servers which can all communicate with each other.
- A means to escape a locked down firewall
  - `quantum` is designed using peer to peer operation which inherently defeats the purpose of escaping a firewall.

## Why quantum?
`quantum` is designed to be a simple lightweight tool to do a specific job. It is meant to serve the purpose of allowing operators to not only build a global private network but to trust it. This is accomplished using state of the art standardized encryption methodologies, coupled with rock solid routing algorithms. 

Operators should look at `quantum` when they need a tool to solve network issues between servers running in different cloud providers and private datacenters around the world. 

Take a look at our [use cases page](https://github.com/Supernomad/quantum/wiki/Use-cases) for detailed information on what kind of problems `quantum` can solve.