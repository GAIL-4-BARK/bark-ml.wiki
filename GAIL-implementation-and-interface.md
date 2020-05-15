# GAIL algorithm:
## Terms:
* __expert__: The expert agent whose behavior needs to be imitated by the GAIL agent.
* __environment__: The whole world containing the agent it self. In BARK this is the `World` object.
* __agent state__: The state of the agent in the control theory sense. (e.g. position, velocity, orientation...)
* __environment state__: every state of the environment. (including the states of every agent)
* __observation__: The part of the environment state that the agent can sense. It can also contain deduced metrics such that the distance of the next vehicle from the agent. This is deduced from the position of the two vehicles.
* __action__: The act through which the agent is able to influence the environment. (e.g. steering angle and acceleration in the case of the `SingletrackModel`)
* __step__: During which the agent receives an observation, acts based on this observation and hence gets into a new state.
*__episode__: An episode is a series of steps. An episode either ends if the agent has reached its goal or if the maximum number of steps in the episode is exceeded.
* __generator__: A network of the GAIL agent which maps the observed state into an action. (receives an observation and outputs a corresponding action)
* __discriminator__: A neural network of the GAIL agent, which receives an observation of the world and a corresponding action and tries to classify it into agent and expert behavior.
* __replay buffer__: A stack of previously recorded interactions with the environment containing an observation and a corresponding action that was carried out by the generator. It has got a fixed max size. If new points are inserted beyond this limit, the oldest point is discarded from the buffer.
* __expert buffer__: A stack of recorded interactions of the expert containing an observation and a corresponding action that was carried out by the expert.
* __warm up__: The section of the training when the agent takes pure random actions. In this phase the generator network is not used and the agent basically just acts blindly irregardless of the current state. This is only necessary to fill up the replay buffer for the first time.

## Basic algorithm:
This part describes the GAIL algorithm as it is implemented in `tf2rl`.

The training consists of two main parts which alternate: 
1. Interacting with the environment to sample points which are then stored in the replay buffer
2. Training both the generator and the discriminator networks

In the tf2rl example it is implemented in such a way that the agent interacts with the environment for several steps (possibly for several episodes). During this, every observation and action pair is pushed into the replay buffer. After some specified number of steps the networks are trained. 1-1 batch is sampled from the replay buffer and also from the expert buffer and the networks are trained based on these. Then the training starts over from interacting with the environment. During warm up no training takes place. It is only for initializing the replay buffer with a lots of possibly significantly different points.




