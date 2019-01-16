# Pre-Experiment: 
### Comparison of DDQN with PrioritizedDDQN
If there are no significant differences in performance we will only use a DDQN with prioritized memory to reduce the number of total experiments to run.

Task: Tunnel

Representation-learner = Flatten
### Parameters:
memory_delay = 0

init_eps = 1.0

memory_eps = 0.8

min_eps = 0.01

eps_decay = 20000

|Policy-learner|Score|Training-time (Note: not on same machine)
|---|---|---|
|DDQN|  |  |
|PrioDDQN| 199.1 | 63min |

I also ran experiments with CartPole using all three architectures and 10.000 Episodes.


|Policy-learner|Score|Training-time»
|---|---|---|
|DDQN|  |  |
|PrioDDQN| 114.6 | 72.93min |
|PrioDuelingDQN| 56.9 | 27min (mostly due to the bad performance) |

# Final Experiments:

Policy-learners: (DDQN), PrioDDQN, PrioDuelingDQN

Representation-learners: ConvolutionalJanusAE, ConvolutionalCerberusAE, ConvolutionalVariationalAE

Tasks: (Tunnel, Evasion, EvasionWalls), Tunnel, (4 Pathing-tasks)

### Parameters:

Train for 1.000.000 Episodes

n_hidden=32

memory_delay = 10000

init_eps = 1.0

memory_eps = 0.8

min_eps = 0.01

eps_decay = 20000

| ID | Policy-learner | Representation-learner | Task | Running | Done | Score 
|---|---|---|---|---|---|---|
| 1  | DDQN           | ConvCerberus | (Tunnel, Evasion, EvasionWalls) | [] | [] |  |
| 2  | DDQN           | ConvCerberus | Tunnel                          | [] | [] |  |
| 3  | DDQN           | ConvCerberus | (4 Pathing)                     | [] | [] |  |
| 4  | PrioDDQN       | ConvJanus    | (Tunnel, Evasion, EvasionWalls) | [] | [] |  |
| 5  | PrioDDQN       | ConvJanus    | Tunnel                          | [] | [] |  |
| 6  | PrioDDQN       | ConvJanus    | (4 Pathing)                     | [] | [] |  |
| 7  | PrioDDQN       | ConvCerberus | (Tunnel, Evasion, EvasionWalls) | [] | [] |  |
| 8  | PrioDDQN       | ConvCerberus | Tunnel                          | [] | [] |  |
| 9  | PrioDDQN       | ConvCerberus | (4 Pathing)                     | [] | [] |  |
| 10 | PrioDDQN       | ConvVAE      | (Tunnel, Evasion, EvasionWalls) | [] | [] |  |
| 11 | PrioDDQN       | ConvVAE      | Tunnel                          | [] | [] |  |
| 12 | PrioDDQN       | ConvVAE      | (4 Pathing)                     | [] | [] |  |
| 13 | PrioDuelingDQN | ConvJanus    | (Tunnel, Evasion, EvasionWalls) | [] | [] |  |
| 14 | PrioDuelingDQN | ConvJanus    | Tunnel                          | [] | [] |  |
| 15 | PrioDuelingDQN | ConvJanus    | (4 Pathing)                     | [] | [] |  |
| 16 | PrioDuelingDQN | ConvCerberus | (Tunnel, Evasion, EvasionWalls) | [] | [] |  |
| 17 | PrioDuelingDQN | ConvCerberus | Tunnel                          | [] | [] |  |
| 18 | PrioDuelingDQN | ConvCerberus | (4 Pathing)                     | [] | [] |  |
| 19 | PrioDuelingDQN | ConvVAE      | (Tunnel, Evasion, EvasionWalls) | [] | [] |  |
| 20 | PrioDuelingDQN | ConvVAE      | Tunnel                          | [] | [] |  |
| 21 | PrioDuelingDQN | ConvVAE      | (4 Pathing)                     | [] | [] |  |