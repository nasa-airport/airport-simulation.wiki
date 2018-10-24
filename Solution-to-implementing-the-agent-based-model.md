## 1. Background
Currently the simulation employs the deterministic model, where all aircrafts are closely following what the scheduler tells them to do. We need to implement an agent-based model, in which aircrafts could decide what they should do next by themselves according to the scheduler's instruction. In other words, after being assigned the next target position by the scheduler, an aircraft/agent adjusts its movement based on the surroundings.

## 2. Solution
### 2.1 Car-following algorithm
Since all agents could share an identical and intuitive car-following model in our project, we plan to employ the equation below from [1]:
             an(t) = α * Vn(t)^β * (ΔVn(t-τn) / ΔVn(t-τn)^γ)
where an(t) is the acceleration of the subject agent n at time t, ΔVn(t-τn) is the speed difference between the subject agent and the preceding one at time (t-τn), τn is the reaction time, and α, β, γ are parameters. In addition, we set a maximum of velocity to limit the speed.

### 2.2 Potential Changes
To implement the agent based model, there are several parts need to be changed in our solution.

**itinerary.py:**: Previously, the itinerary contains a list of nodes on the node-link model as targets, because the agents only stop at nodes. However, in the agent-based model, each aircraft decides its velocity, and it can hardly stand on a node exactly at the end of a tick. Instead, they may stop at anywhere on links. Thus, we decide to store the links as targets in an itinerary. Also, now its index field means the number of the link, and a distance and the start_node be add to position an aircraft on the link.  
                            o------------x-------o-----------o  
                            |     |      |       |           |    
                      start_node  dist  agent    node        node  

**aircraft.py:**: We plan to create a Movement class whose attributes includes velocity and acceleration, as well as methods to update these values. The Aircraft class add a instance of Movement as its new attributes. 

**scheduler:** 

## Reference:
[1] [Incorporating human-factors in car-following models: A review of recent developments and research needs](https://www.sciencedirect.com/science/article/pii/S0968090X14002551)