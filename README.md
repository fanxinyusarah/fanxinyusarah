# Xinyu Fan

I'm a computer science undergraduate at NYU Shanghai. I study how robots use what they see and remember to navigate unfamiliar spaces. One question I keep coming back to is how a robot can tell when it has reached its goal.

## Selected projects

### [Image-goal navigation with LeWorldModel](https://github.com/fanxinyusarah/lewm-navigation-capstone)

For our NYU Shanghai capstone, we tested whether a world model could guide a robot toward a goal shown in a photo. I replayed 200 trajectories in Habitat to separate two problems. Did the robot get close enough, and did it know when to stop? On the same paths, matching image features and using simulated depth led to 45 correct stops, compared with 7 using visual similarity alone.

### [Visual learning across ultrasound datasets](https://github.com/fanxinyusarah/birp-continuous-agreement)

In our [preprint](https://arxiv.org/abs/2611.33843), we studied whether uncertain pixels still provide useful information when a segmentation model moves to a new dataset. Our method gives each pixel a weight based on how confident a pretrained model is and how closely it agrees with a teacher network. The repository includes training code and [results from 207 runs](https://github.com/fanxinyusarah/birp-continuous-agreement/blob/main/results/available_run_metrics.json).

### [Continuous control with DDPG](https://github.com/fanxinyusarah/ddpg-rl-final-project)

We implemented DDPG in PyTorch and trained an agent to swing up and balance a simulated pendulum. We compared how consistently the agent learned across five training seeds with and without weight decay in the critic. [Results and videos](https://github.com/fanxinyusarah/ddpg-rl-final-project/tree/main/ddpg_pendulum_results)

### [Building a robot for the stage](https://github.com/fanxinyusarah/performingrobots)

Our team built a robot that performed in a play. The [build journal](https://github.com/fanxinyusarah/performingrobots/blob/main/journal.md) follows the project from our first sketches to the final performance, including how we coordinated movement, lighting, and sound.
