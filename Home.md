# Functional Requirements:

* Add Comments: Users should be able to add comments to posts.
* Add Replies: Users should be able to reply to comments, including nested replies.
* Like Comments: Users should be able to like comments.
* Dislike Comments: Users should be able to dislike comments.
* View Comments: Users should be able to view the first level of comments on a post. Clicking on "view replies" should fetch the next level of comments.

# Non-functional Requirements:

* Performance: The system should be responsive and deliver comments quickly, with low latency.
* Reliability: The service should be highly available and reliable, ensuring that comments are not lost and the system remains operational even in the event of failures.
* Security: The service should implement proper authentication and authorization mechanisms to ensure that only authorized users can add comments, like/dislike, and view replies.
* Data Integrity: Comments, likes, and dislikes should be stored securely and maintain data integrity to prevent data loss or corruption.
* Monitoring and Logging: The system should have robust monitoring and logging capabilities to track performance, detect errors, and troubleshoot issues.
* Scalability Testing: The system should undergo thorough scalability testing to ensure it can handle the expected load and gracefully scale when necessary.