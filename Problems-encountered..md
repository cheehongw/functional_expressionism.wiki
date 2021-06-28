In Milestone 2, we had originally planned to implement many features, but we either failed to realise them, or had to reconsider the feasibility of these features. This section outlines some of the problems faced by both team members during development.

## Software design

The design for the frontend application leaves much to be desired. As this was the first time that either member did any frontend implementation, the file structure and application design feels cluttered and messy. 

## Problems with dataset

As we started late with the backend server, we did not have time to anticipate the problems that may arise when we initialise the database.

One problem was underestimating the scale of the data available. However, there are hundreds of dish entries per stall and 20 over stalls per location, making it near impossible for 2 people to finish on their own. We realised this quite late into milestone 2 and did not have time to implement a user contribution system.

Moreover, the unexpected nature of the data formats out in the wild delayed our plans. For example, in our `dishModel`, we expected 1 pricing for every dish. However, the reality is that there could be multiple pricing for the same dish, such as a student and public price, different prices for different portion sizes etc.