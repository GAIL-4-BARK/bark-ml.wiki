# GAIL algorithm:
## Terms:
* __expert__: The expert agent whose behavior needs to be imitated by the GAIL agent.
* __environment__: The whole world containing the agent it self. In BARK this is the `World` object.
* __agent state__: The state of the agent in the control theory sense. (e.g. position, velocity, orientation...)
* __environment state__: every state of the environment. (including the states of every agent)
* __observation__: The part of the environment state that the agent can sense. It can also contain deduced metrics such as the distance of the next vehicle from the agent. This is deduced from the position of the two vehicles.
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

Normally the GAIL training goes as follows: A batch of state-action pairs is sampled from the replay buffer and also from the expert buffer. These are feed to the discriminator. The discriminator predicts, which state-action pairs come from the expert and which come from the agent. Based on the prediction errors it is then trained. After that, based on the predictions of the discriminator for the points which came from the agent, the agent is trained. The discriminator tries to guess 1 for expert points and 0 for agent points. From this, the loss of the generator is calculated with negative logarithm. So basically the loss will be very large for state-action pairs for which the discriminator predicted a near 0 value, that is the discriminator could tell with high confidence that this action must have come from the agent.

In tf2rl however, the GAIL agent is implemented as follows: The GAIL class it self contains only the discriminator network and a complete DDPG agent is used as the generator. DDPG is an actor-critic method where there is 2 neural networks: The actor is trying to map states to actions and the critic is trying to map state-action pairs to rewards. After each action carried out by the actor, the agent receives a reward from the environment. A reward prediction is also carried out by the critic for the same state-action pair. Based on the difference between the predicted and the real reward the critic network is trained. After that the actor is also trained based on the predicted reward of the critic network. The gradient descent is carried out so that the actor is trying to maximize the reward that it will receive from the critic. (In the mean time the critic is trying to give very similar rewards to the real environment rewards.)

With this implementation the training goes as follows: the discriminator network (so the GAIL class instance) is given a batch of expert and a batch of interaction training point and a prediction is made for each of them whether they come from the expert or from the agent. Then the discriminator is trained accordingly. After this, the DDPG agent is given the judgement of the discriminator for the agent state-action pairs as if these were the rewards from the environment. So in this respect the critic network of the DDPG agent basically tries to guess what the discriminator network will predict for a state-action pair. In this respect the learning will probably be different from the normal GAIL case. Instead of having a discriminator which tells the generator directly how good it can imitate an expert, we have an intermediate network which tries to guess what the discriminator will say for a given state-action pair. This will probably slow down the learning, since the generator does not receive the judgement from the discriminator immediately but there is a third network which will possibly act as a puffer at the beginning. If this structure turns out to have very poor training properties, we will have to implement it differently.

## BARK interfacing

BARK-ml uses an interface that makes it easier for RL agents to interact with BARK. First of all it implements methods which are identical to OpenAI-gym methods for example `step` or `reset`. Secondly instead of waiting for a state trajectory, it waits only for an action from the agent. All these modifications to normal BARK are achieved by the class `RuntimeRL` in `src/rl_runtime.py`. 

A `RuntimeRL` class has got the following most important members and methods:
* observer
* evaluator
* action wrapper
* snapshot(observed_world, action)
* step(action)


__observer__: Most importantly implements the method `observe(observed_world)`, which returns an observed state vector based on an ObservedWorld object. There are several kinds of observers implemented in `src/observers`. All of them is able to 'sense' the world in different ways. However all of them contain the `observe(observed_world)`
and hence is able to return a simple observation vector.

__evaluator__: Returns a reward based on the state, action and next state tuple according to some specification. This is however not very important in the GAIL case, since here we optimize not to receive high rewards from the environment but to act as similarly to expert as possible.

__action wrapper__: This makes it possible to interact with the environment with actions instead of state trajectories. It has got an `action_to_behavior(world, action)` method which creates a state trajectory for an action. This is basically a simple integration based on some dynamical model. It integrates the state of the agent forwards with constant actions with a small step size. 

__snapshot(observed_world, action)__: Takes the observed world and the actual action of the agent and creates a snapshot of it, that is it returns the tuple: `(next_state, reward, done, info)`. (done is a flag whether the current episode is done with this step)

__step__(action): This is a function which is also implemented for every environment in OpenAI gym. It takes an action from an agent and steps the environment one step forwards. It also returns the resulting `(next_state, reward, done, info)` tuple. (It invokes the snapshot function.)

In this respect, no very difficult interfacing between BARK-ml and tf2rl is needed. At the beginning the GAIL agent can be instantiated based on the environments observation and action specification (`env.observation_spec()` and `env.action_spec()`). After that the interaction with the environment is relatively straightforward through the `RuntimeRL` class. 

An important thing to do is to extract expert observation-action pairs from the interaction dataset and store them in a `.pkl` file as it is stored in tf2rl. Then these expert observation-action pairs can be easily read from this file by the GAIL agent during training. <br>
The object needed for a `.pkl` file has to look like this (in the GAIL example script 20 similar files are used): <br>
```
Type: <class 'dict'> with Length: 5

Key: "obs" yields Type <class 'numpy.ndarray'> of Shape (1000, 3)
         [ 0.10522129 -0.99444884  0.41656697]
         [ 0.08667339 -0.9962368  -0.3726831 ]
         [ 0.02263435 -0.9997438  -1.2829199 ]
         [-0.08754287 -0.99616075 -2.205827  ]
         [-0.24343088 -0.96991825 -3.1649303 ]
         .
         .
Key: "next_obs" yields Type <class 'numpy.ndarray'> of Shape (1000, 3)
         [ 0.08667339 -0.9962368  -0.3726831 ]
         [ 0.02263435 -0.9997438  -1.2829199 ]
         [-0.08754287 -0.99616075 -2.205827  ]
         [-0.24343088 -0.96991825 -3.1649303 ]
         [-0.43751165 -0.8992127  -4.138559  ]
         .
         .
Key: "act" yields Type <class 'numpy.ndarray'> of Shape (1000, 1)
         [-0.28942305]
         [-1.0870609]
         [-1.1539961]
         [-1.4132171]
         [-1.6412679]
         .
         .
Key: "rew" yields Type <class 'numpy.ndarray'> of Shape (1000, 1)
         [-2.164775]
         [-2.2173686]
         [-2.5627196]
         [-3.2390256]
         [-4.3047633]
         .
         .
Key: "done" yields Type <class 'numpy.ndarray'> of Shape (1000, 1)
         [0.]
         [0.]
         [0.]
         [0.]
         [0.]
         .
         .
```
## Hyperparameters
Generator:
```
params["ML"]["BehaviorGAILAgent"]["Generator"]["LearningRateActor"] = 0.0001
params["ML"]["BehaviorGAILAgent"]["Generator"]["LearningRateCritic"] = 0.0004
params["ML"]["BehaviorGAILAgent"]["Generator"]["ActorFcLayerParams"] = [400, 300]
params["ML"]["BehaviorGAILAgent"]["Generator"]["CriticJointFcLayerParams"] = [400, 300]
# standard deviation for noise being added to the actor's action given state
params["ML"]["BehaviorGAILAgent"]["Generator"]["Sigma"] = 0.1
# tau: parameter used for updating the weights of actor and critic
# new_weight = (1 - tau) * new_weight + tau * old_weight
# The permitted range is 0 < tau <= 1,
# with small tau representing an incremental update,
# and tau == 1 representing a full update (that is, a straight copy)
params["ML"]["BehaviorGAILAgent"]["Generator"]["Tau"] = 0.005
params["ML"]["BehaviorGAILAgent"]["Generator"]["BatchSize"] = 100
```

Discriminator:
```
params["ML"]["BehaviorGAILAgent"]["Discriminator"]["FcLayerParams"] = [400, 300]
params["ML"]["BehaviorGAILAgent"]["Discriminator"]["LearningRate"] = 0.0004
params["ML"]["BehaviorGAILAgent"]["Discriminator"]["BatchSize"] = 32
```


