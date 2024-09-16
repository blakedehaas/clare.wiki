Here’s the formatted conversation:

---

**Blake DeHaas**  
*9:30 AM*  
*What if we created an interpolation of data points using the kNN technique over a period of a month and trained the model on that "filled-in" dataset of the Earth?* We only have an arc of the Earth's actual measurements from the satellite orbiting the Earth, so we could create a "simulated" version of the entire Earth using kNN. This wouldn't require any GPU training time while we wait.  

How many particles, on average, will another particle be interacting with, given an arbitrary electron temperature and electron density? Let's say the answer is Xi.  
We could look at the "Xi" number of nearest neighbors (which could be simulated particles) and interpolate a global measurement of electron temperature and electron density. The model could optimize this simulation over time by training on the actual temporal data values. For example, every month, we could create a new simulation for that month.

Then, we could train the "main" simulation of the atmosphere, which you would compare to your physics-based model.  

---

**Michael Liang**  
*9:37 AM*  
I don’t quite understand what you’re trying to do. Can you explain it more simply for me? *Are you trying to make the training data more granular with simulated data (knn averages)?*  

---

**Blake DeHaas**  
*9:37 AM*  
Not more granular *temporally*, but more granular *locationally*.  

---

**Michael Liang**  
*9:37 AM*  
Forgive me if it’s a stupid question, but I’ve mostly worked with deep learning, so more fundamental statistical techniques are new to me.  

---

**Blake DeHaas**  
*9:38 AM*  
I love it! I can bring the low-level fundamentals.  

---

**Michael Liang**  
*9:38 AM*  
What axis would you perform kNN over?  
*What constitutes “close”?*  

---

**Blake DeHaas**  
*9:39 AM*  
This is the arc created on Earth that the satellite is responsible for measuring.  

*Image 1:*  
*(An image of a satellite orbiting Earth, forming an arc between two points on the surface.)*

We can interpolate the neighboring arcs using the kNN technique to the north, east, south, and west. As more arcs are made each day (assume 15 times per day), we can update the ground truth model by adding 15 arcs of actual measurements.  
Over a month, that’s 450 arcs we could use to perform kNN on, creating a full "snapshot" of Earth’s measurements for that day/month.  
We can then update the simulation for the next month by feeding in that data, training on it, and updating the weights for predicting.

*Image 2:*  
*(An image showing a satellite orbit creating multiple intersecting arcs around Earth, forming a geometric pattern.)*

We can interpolate the polygons created by these intersecting arcs using kNN.  

---

**Michael Liang**  
*9:45 AM*  
I see. So, the theory is that for every time point, you have measurements of the full plasmacloud:  
1. One real measurement from the satellite  
2. The rest are simulated with kNN averaging  
Is that correct?  

---

**Blake DeHaas**  
*9:56 AM*  
Yes, exactly. Since the satellite never passes over the same location twice (except for edge cases), we could use anomaly injection or dropout training to compensate. So, we assume one real measurement from the satellite, with kNN simulated data filling in the gaps. We could create a smooth loss function to generate a continuous curve of predictions.  

---

**Michael Liang**  
*10:00 AM*  
Got it. My initial concern is that by doing this, we're not injecting new distributions into the model, so the model might just learn to "smooth out" its predictions.  

---

**Blake DeHaas**  
*10:01 AM*  
What if we extended the time period over an entire year, replicating the cycle of seasonal changes, and trained the kNN model on that? We could use k-fold validation by splitting the data temporally and training on all ten folds.  

This would capture the temporal nature of the data over one year, including seasonal cycles and the day-night cycle. For the prototype, we could train on the entire dataset and interpolate a global model over the 8-ish years of satellite data, then test on the remaining 2+ years.  

This would also let us visualize the simulation and see what we’re working with. Additionally, I’ve developed an architecture for a more advanced machine learning technique that we can implement. If kNN doesn’t work, we can compare this model's performance.  

---

**Michael Liang**  
*10:14 AM*  
I’ll need to think deeper about this, but my concern remains: kNN may smooth out unseen distributions rather than introducing new signals. It feels a bit like recursive training on its outputs, which could be problematic. But I could be wrong, so I’d encourage you to try a simple version to see if it works.  

---

**Blake DeHaas**  
*10:15 AM*  
Right, recursive training is a key idea. *It’s about improving the model as it learns the temporal context*.  

---

**Michael Liang**  
*10:16 AM*  
I should mention that I’m not a domain expert here, so this is purely from a statistics and ML perspective.  

---

**Blake DeHaas**  
*10:18 AM*  
We can experiment with various methods to tweak how the synthetic data is generated. For the prototype, we should peer-program the development. I can work on the model, but I can’t train it without the synthetic dataset.  

From a statistical perspective, I’d look into creating a probability density function for this synthetic data as well.  

---

**Michael Liang**  
*10:22 AM*  
Yeah, sounds good. Usually, when multiple researchers work on a problem, we document our baseline performance on a fixed test set and then note any experimental improvements. For example:

- Baseline accuracy: 90%  
- Experiment 1 (using kNN): 91%  
- Experiment 2 (using XXX): 92%  

This way, we can explore different ideas and measure their effectiveness on a standardized benchmark.  

---

**Blake DeHaas**  
*10:23 AM*  
Great idea! Let’s implement that here.  

*GitHub link:*  
*I want to get more comfortable with Git. Could you add me as a collaborator?*  

---

**Michael Liang**  
*10:23 AM*  
Sure, my Git username is *michaelliangau*.  

---