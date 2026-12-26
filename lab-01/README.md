# Dynamic Routing with RIP Version 2

I connected 3 networks using dynamic routing, and the PCs on the different networks were able to communicate.

## What I learned

With dynamic routing, I tell each router only about the networks **directly connected** to it. RIP (Routing Information Protocol) shares that information with the other routers, and they build their routing tables automatically.

## Configuration

```
configure terminal
router rip
version 2
no auto-summary
network <directly-connected-network>
end
```

| Command | What it does |
|---|---|
| `configure terminal` | Enters configuration mode |
| `router rip` | Starts RIP and opens its settings |
| `version 2` | Uses RIP version 2, which sends the subnet mask with each route |
| `no auto-summary` | Stops the router from summarising subnets into one large classful network |
| `network` | Adds a directly connected network (repeat for each one) |
| `end` | Leaves configuration mode |

### Network Topology

![Network Topology](<screenshots/topology.png>)

### Commands configured on Router 1

![Router 1 commands](<screenshots/Screenshot From 2026-12-26 19-23-44.png>)

### Commands configured on Router 2

![Router 2 commands](<screenshots/Screenshot From 2026-12-26 19-24-09.png>)

### Packets moving from one network to another

[Watch the screen recording](<Screencast From 2026-12-26 19-22-02.webm>)
