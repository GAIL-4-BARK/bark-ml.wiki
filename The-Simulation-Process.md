For Understanding how to implement our GAIL-agent, it is critical to know the system and its functioning where it is later implemented. This short intro provides a rough overview of the simulation process as the core of the BARK environment.

The Simulation in BARK follows the simple pattern of repetitive processing the activities of Planning and Execution for all cars (in the following more generally defined as agents) in a sequential manner for a specified number of steps. For each simulation-step its size has to be defined in fractions of a second. At the moment it´s only possible to define a uniform step size for the whole simulation. This is also shown in the following graphic.

![Simulation_Process_Overview](https://user-images.githubusercontent.com/39998047/82324663-4bb08000-99da-11ea-9dd8-2683618857a3.png)

For running the actual raw simulation only the configured world and it´s Step()-Function is needed. An overview for this function is given below.

![WorldStep_Overview](https://user-images.githubusercontent.com/39998047/82322647-2706d900-99d7-11ea-90c5-d8781167236b.png)

1. Involved Objects during Simulation

First it helps to understand the participants in the process. 

The world-object comprises all other participants. It stores a pointer to the OpenDrive-Map, has an AgentMap (list of pairs of pointers to agents and its corresponding IDs), the current time in the simulation, an Rtree (multidim-indexing database for geometrical queries) with all agents inside and a flag for the function of removing agents. Other things like evaluators are not directly needed in the simulation process. The ObservedWorld-object is inherited from the world-object and therefore also holds information not only available to the specific agent but the whole AgentMap. It extends the world object with a couple of new function tailored to the world-observation from an agents point of view. An agent itself holds for the simulation pointers to its behavior-, dynamic- and execution-model as well as stores the history of the state-action pairs he was in. The behavior model stores a trajectory, the last action and a signal variable for the current status of the agent. The Execution model stores an optimized trajectory.

2. Simulation Step

Basically, in each Simulation Step the current world calls one time its .Step()-Function. Further the .Step()-Function is simply splitted into the DoPlanning- and DoExecution-function.
* DoPlanning:

Inside the DoPlanning-Function, at first the current position (X,Y,Theta) of all agents from the AgentMap in the world is extracted and stored in the Rtree as an geometrical box representation (Rtree-Update). Then the current world is cloned (all agents, objects and evaluators) to a new instance the which I call the "New_World". For every agent in the AgentMap of "New World" the following procedure is done:
(1) The ObservedWorld for the agent based on "NewWorld" and its AgentID is generated.
(2) On the basis of his ObservedWorld and the size of the simulation step (simulation timestep) the behavior model generates a trajectory from the current state to the a state at the end of the simulation step. The trajectory is implemented as an Eigen::Matrix with dynamic size (see graphic below).

![Trajectory](https://user-images.githubusercontent.com/39998047/82324366-cd53de00-99d9-11ea-8d12-0f1b66765e59.png)

The columns represent the state of the car, which consists of five dimensions time, x-coordinate, y-coordinate, theta-angle and velocity.
In principle it shows the pose of the car during the simulation step at different points in time (Acts like a Simulation inside a Simulation). The number of points between the startpoint and endpoint of the simulation step is not fixed! So it can be possibly just one new pose which would be only one row added to the current vehicle state.
After the trajectory is generated the last action, which was conducted to reach the endpoint of the simulation step, is stored. For an agent exists different types of actions, it can be a continous 1D action (double value), a discrete action (unsigned int) or an Input (column vector).
(3) The execution model can optionally optimize the generated trajectory based on car dynamics and so on to reach a "smooth" (minimum of steering and accelaration needed) trajectory. This optimized trajectory is stored inside the execution model, so the trajectory from behavior model keeps untouched. Also the stored last_action of the behavior model is not changed.

* DoExecution:
(1) Inside the DoExecution-Function is first a simple loop over all the agents in the AgentMap of "NewWorld", where the lastest state from the optimized trajectory of the execution model is taken and combined with the last action stored in the behavior model to an State-Action Pair. This is then pushed into the history-list of the agent. The length of the history is limited, so in case of overloading the eraliest pairs will be deleted.
(2) Every Agent which behavior-status has expired or is outside of the map area will be erased from the AgentMap.

Sum-Up for the GAIL-Team:
Input for the agent:
* observed world - but we might have to restrict the access inside the object as it holds all information of the current world (all other agents, its states and actions + the map).
Needed output of the agent: 
* one new state as a trajectory is enough
* also need to specify one last action




 





