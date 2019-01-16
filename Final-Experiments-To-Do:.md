Policy-learners: DDQN, PrioDDQN, PrioDuelingDQN

Representation-learners: ConvolutionalJanusAE, ConvolutionalCerberusAE, ConvolutionalVariationalAE

Tasks: (Tunnel, Evasion, EvasionWalls), Tunnel, (4 Pathing-tasks)

Parameters:

Train for 1.000.000 Episodes

n_hidden=32

memory_delay = 10000

init_eps = 1.0

memory_eps = 0.8

min_eps = 0.01

eps_decay = 10000