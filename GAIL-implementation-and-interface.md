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

## TF2RL implementation:
This part describes the GAIL algorithm as it is implemented in `tf2rl`.

The training consists of two main parts which alternate: 
1. Interacting with the environment to sample points which are then stored in the replay buffer
2. Training both the generator and the discriminator networks

In the tf2rl example it is implemented in such a way that the agent interacts with the environment for several steps (possibly for several episodes). During this, every observation and action pair is pushed into the replay buffer. After some specified number of steps the networks are trained. 1-1 batch is sampled from the replay buffer and also from the expert buffer and the networks are trained based on these. Then the training starts over from interacting with the environment. During warm up no training takes place. It is only for initializing the replay buffer with a lots of possibly significantly different points.

Normally the GAIL training goes as follows: A batch of state-action pairs is sampled from the replay buffer and also from the expert buffer. These are feed to the discriminator. The discriminator predicts, which state-action pair comes from the expert and which come from the agent. Based on the errors it is then trained. After that, based on the predictions of the discriminator for the points which came from the agent, the agent is trained. The discriminator tries to guess 1 for expert points and 0 for agent points. From this the loss of the generator is calculated with negative logarithm. So basically the loss will be very large if for a state-action pair the discriminator said a near 0 value, that is the discriminator could tell with high confidence that this action must have come from the agent.

In tf2rl however, the GAIL agent is implemented as follows: The GAIL class it self contains only the discriminator network and a complete DDPG agent is used as the generator. DDPG is an actor-critic method where there is 2 neural networks: The actor is trying to map states to actions and the critic is trying to map state-action pairs to rewards. After each action carried out by the actor, the agent receives a reward from the environment. A reward prediction is also carried out by the critic for on the current state-action pair. Based on the predicted and on the real reward the critic network is trained. After that the actor is also trained based on the predicted reward of the critic network. The gradient descent is carried out so that the actor is trying to maximize the reward that it will receive from the critic. (In the mean time the critic is trying to give very similar rewards to the real environment rewards.)

With this implementation the training goes as follows: the discriminator network (so the GAIL class instance) is given a batch of expert and a batch of interaction training point and a prediction is made for each of them whether they come from the expert or from the agent. Then the discriminator is trained accordingly. After this, the DDPG agent is given the output of the discriminator for the agent trajectories as if these were the rewards from the environment. So in this respect the critic network of the DDPG agent basically tries to guess what the discriminator network will predict for a state-action pair. In this respect the learning will probably will be different as in a normal GAIL case. Instead of having a discriminator which tells the generator how good it can imitate an expert, we have an intermediate network which tries to guess what the discriminator will say for a given state-action pair. This will probably slow down the learning, since the generator does not receive the judgement from the discriminator immediately but there is a third network which will possibly act as a puffer at the beginning. If this structure will have very poor training properties, we will have to implement it differently.




