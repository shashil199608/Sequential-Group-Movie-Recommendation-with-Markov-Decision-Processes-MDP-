🎯 Problem Statement

Given a group of users G, recommend a sequence of movies that:

Maximizes overall group satisfaction

Balances individual preferences

Adapts based on previously recommended movies

🎯 Objective

Design and implement a sequential group recommendation algorithm that:

Learns group behavior
Updates recommendations dynamically
Ensures fairness among group members
Scales efficiently to large sparse datasets

📂 Dataset

MovieLens 100K Dataset

100,000 ratings

943 users

1,682 movies

Ratings from 1–5 scale

🧠 Methodology
Step 1 – User-Item Rating Matrix

Construct a matrix R (users × movies) where:

Rows → users

Columns → movies

Values → ratings

This sparse matrix forms the foundation for similarity and reward computation.

Step 2 – User Similarity Calculation

To capture shared interests, we compute cosine similarity between users:

sim(i,j)=Ri​⋅Rj / ∣∣Ri​∣∣ ∣∣Rj​∣∣​​

Where:
Ri​,Rj are rating vectors of users i and j

This helps:

Identify similar users

Aggregate group preferences effectively

Step 3 – Markov Decision Process (MDP) Modeling

The recommendation process is modeled as an MDP:

Transition Function T(m,n)

Represents the probability of moving from movie m to movie n:

Based on group ratings

Frequently liked movies get higher transition probabilities

Reward Function R(n)

Measures group satisfaction:

R(n)=∑u∈G​ru,n/ ∣G∣
Where:

ru,n= rating given by user u for movie n

|G| = number of users in the group

If no ratings exist → reward = 0

Step 4 – Sequential Recommendation

Combine transition and reward:

Q(n)=T(m,n)×R(n)

Rank movies using Q-values

Select top-k movies

Update sequence dynamically

✅ Example Output

For a group of users: [1, 2, 3]

Top 5 recommendations:
[3703, 1587, 333, 3578, 1275]

Corresponding titles:

✔Road Warrior
✔Conan the Barbarian
✔Tommy Boy
✔Gladiator
✔Highlander

Movies are ranked in descending order of group satisfaction score.

⚙️ Tech Stack

✔Python
✔NumPy
✔Pandas
✔Scikit-learn
✔Sparse Matrix Operations
✔Recommender System Concepts
✔Markov Decision Processes

📊 Key Features

✔ Sequential (not static) recommendations
✔ Group-aware decision making
✔ Fairness across members
✔ Dynamic adaptability
✔ Scalable to large sparse datasets
✔ Combines similarity + probabilistic modeling

🚀 Results & Insights

✔Improved group satisfaction compared to single-step recommendations
✔Adaptable to changing group preferences
✔Efficient due to sparse matrix computations
✔Demonstrates practical application of MDPs in recommender systems
