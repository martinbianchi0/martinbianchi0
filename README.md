# Hi, I'm Martín

I'm an AI engineer. I sit down with a team, learn how they work, find where AI fits and build the solution: agents, automations or predictive models. I do it at **Aleph**, an Argentine digital advertising unicorn, for its sales teams, who work with platforms like **OpenAI, Meta and TikTok**.

I'm in my final year of AI Engineering at Universidad de San Andrés, and I do research at its AI and Robotics Lab on how online communities form and what they talk about.

What I enjoy most is making things that are useful, and building the whole thing: the data, the model and the software around it.

## Projects

### [UdeSA-X: a social network with built-in AI](https://github.com/tds-gx-2s2026/udesa-x)

A complete software product in the style of X: a mobile app, a moderation panel and six microservices, deployed on AWS with Kubernetes. *Team of 4.*

- **[AI assistant](https://github.com/tds-gx-2s2026/ai-service) with agents and RAG.** It answers questions with posts from the network and cites them, and the code checks that every citation exists before showing the answer.
- **Multi-agent fact-checker.** It sends one agent per claim to check it on trusted sites, and returns a verdict with quotes. We used evals to measure whether it gets it right, makes up sources or can be manipulated.
- **"For You" feed.** A recommendation algorithm like the ones behind X or TikTok: it works out what each person is into and ranks the posts for them.

### [Lip reading with AI](https://github.com/mateobramer/labios-argentos)

It watches a person speak on video, without audio, and writes what they say in Argentine Spanish. The demo captions you live in front of the camera and runs entirely on a laptop. *Team of 5.*

- **Our own dataset.** There was none for Argentine Spanish, so we built it: about 19 hours of video.
- **Deep learning.** We adapted pretrained models of up to hundreds of millions of parameters, and compared full fine-tuning with LoRA.
- **Local LLM.** The vision model proposes five transcriptions, and an LLM running on the same laptop picks the most coherent one.

### [VisionTrafficGuard: a traffic camera that measures speed](https://github.com/martinbianchi0/VisionTrafficGuard)

It turns a single fixed camera into a speed camera: it measures the speed of each vehicle, reads its license plate and detects who is over the limit. A YOLO model that we fine-tuned finds the vehicles, a homography per lane turns pixels into km/h, and OCR reads the plates. *Team of 3.*

<img src="assets/traffic.jpg" width="560" alt="Traffic camera view: each vehicle with its speed in km/h, and the ones over the limit marked in red">

### [Oil and gas production forecasting platform](https://github.com/damiandistefano/oil-gas-forecast-platform)

It forecasts the monthly oil production of each well from Argentina's public energy data. This is the full MLOps cycle: the data pipeline runs its own quality checks, the model is retrained with new data and only goes into use if it beats the current one, and an API serves the forecasts. *Team of 3.*

### [Robot Maze Runner: a robot that finds its way through an unknown maze](https://github.com/martinbianchi0/robot_maze_runner)

It maps the maze as it goes, works out where it is, plans a route and reaches a goal that it recognizes with its camera. We developed it in simulation with ROS 2, and it completed the mission in the real world on a TurtleBot4. *Team of 4.*

## Algorithms from scratch

- **[Machine learning](https://github.com/martinbianchi0/Machine-Learning):** a neural network with backpropagation, random forest, clustering and PCA in NumPy, without scikit-learn.
- **[Reinforcement learning](https://github.com/martinbianchi0/reinforcement-learning-from-scratch):** REINFORCE, Q-learning and DQN in PyTorch, without RL libraries.
- **[Robotics](https://github.com/martinbianchi0/probabilistic-robotics-from-scratch):** particle filter, Kalman filter, SLAM and six route planners. I programmed them one by one before building the maze robot with my team.
- **[Computer vision](https://github.com/martinbianchi0/Vision-Learning):** the homography and RANSAC that join photos into a panorama (with a teammate). The same repository has a 3D reconstruction from photos (team of 4).

## What I work with

- **AI:** agents, multi-agent systems, RAG, LLM evaluation, prompt engineering, fine-tuning, vector databases
- **Machine learning and data:** PyTorch, scikit-learn, LightGBM, OpenCV, SQL, BigQuery, dbt, Dagster, MLflow
- **Software and cloud:** Python, TypeScript, Java, FastAPI, Node.js, React, Docker, Kubernetes, AWS, Google Cloud

[LinkedIn](https://www.linkedin.com/in/martin-bianchi0/) · bianchis.martin@gmail.com
