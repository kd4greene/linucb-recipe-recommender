# LinUCB Recipe Recommender

A **contextual-bandit recommender** that learns your taste in recipes one recommendation at a time, balancing showing you what it thinks you'll like against trying something it's unsure about.

📓 [Notebook](linucb_recipe_recommender.ipynb)

## Approach
1. **Preference data:** rated 100 recipes and mapped the ratings to the 0–1 range
2. **Features:** one-hot recipe tags plus a bias column
3. **Preference model:** ridge regression (α = 1) on tags, giving each tag a "how much you like this" coefficient
4. **LinUCB:** each recipe's upper confidence bound = predicted score + uncertainty bonus from the ridge covariance
5. **Online run:** 100 recommendations from a cold start, updating after each rating

**Why LinUCB:** because recipes share tags, rating one recipe teaches the model about similar ones. It learns much faster than a bandit that treats every recipe independently.

**Skills:** recommender systems · contextual bandits · ridge regression · exploration vs. exploitation

<sub>Built for AI in the Field (DX704), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026. Problem setup, simulators, and datasets provided by the course.</sub>
