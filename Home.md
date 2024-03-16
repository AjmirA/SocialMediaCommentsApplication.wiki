
## Functional Requirements:
* Add Comments: Users should be able to add comments to posts.
* Add Likes/Dislikes: Users should be able to like or dislike comments.
* Reply to Comments: Users should be able to reply to comments, including nested replies.
* View Comments: The service should provide an API to fetch the first level of comments for a post, and subsequent levels of nested comments should be fetched upon request.
* View Likes/Dislikes: Users should be able to view the list of users who liked or disliked a comment.

## Non-functional Requirements:
* Scalability: The system should be able to handle a large number of concurrent users and comments, with the ability to scale horizontally.
* Performance: The API responses should be fast, even under high load.
* Reliability: The system should be highly available and resilient to failures.
* Consistency: The data should remain consistent across all replicas and partitions.
* Security: The service should implement proper authentication and authorization mechanisms to ensure data security.
* Monitoring: The system should have monitoring in place to track performance, errors, and resource utilization.

## Estimates:
### Transactions Per Second (TPS):
* Comments per Post: 1000 comments per post.
* Levels of Nesting: Each comment has 100 levels of nesting.
* Calculate Concurrent Connections:  To estimate the number of concurrent connections the server needs to handle at peak load.
* Assuming a reasonable average response time of 100 milliseconds (0.1 seconds), the number of concurrent connections can be calculated as:
* Concurrent Connections = TPS * Response Time = 6000 * 0.1 = 600.

### Database Capacity:
* Comment Size: Assuming an average comment size of 1KB.
* Comments per Post: 1000 comments per post.
* Levels of Nesting: Each comment has 100 levels of nesting.
* Total Data per Post = (1KB * 1000 * 100) ≈ 100 MB for comments alone.
* Considering associated likes/dislikes and replies, let's assume the total data per post to be around 200 MB.
* Posts per Hour: Assuming 1000 posts per hour.

Total Data per Hour:
Total Data per Hour = (200MB * 1000) ≈ 200 GB per hour.
 hour.

### HLD:

![SocialMediaComments HLD drawio](https://github.com/AjmirA/SocialMediaCommentsApplication/assets/51353790/93e77c9f-7467-4f54-95b9-69506353a384)

Base Url: http://localhost:8080/api/comments

## API Documents:

### Add Comment
* Endpoint to add a new comment to a post.
* URL: /add
* Method: POST
* Request Parameters:
* postId (String, required): The ID of the post to which the comment belongs.
* userId (String, required): The ID of the user who is posting the comment.
* content (String, required): The content of the comment.
* Response:
* Status Code: 201 Created
* Response Body: JSON object representing the newly created comment.


### Add Reply
* Endpoint to add a reply to an existing comment.
* URL: /reply
* Method: POST
* Request Parameters:
* parentCommentId (String, required): The ID of the parent comment to which the reply is being added.
* userId (String, required): The ID of the user who is posting the reply.
* content (String, required): The content of the reply.
* Response:
* Status Code: 201 Created
* Response Body: JSON object representing the newly created reply.

### Like Comment
* Endpoint to like a comment.
* URL: /{commentId}/like
* Method: POST
* Path Parameters:
* commentId (String, required): The ID of the comment to be liked.
* Request Parameters:
* userId (String, required): The ID of the user who is liking the comment.
* Response:
* Status Code: 200 OK

### Dislike Comment
* Endpoint to dislike a comment.
* URL: /{commentId}/dislike
* Method: POST
* Path Parameters:
* commentId (String, required): The ID of the comment to be disliked.
* Request Parameters:
* userId (String, required): The ID of the user who is disliking the comment.
* Response:
* Status Code: 200 OK

### Get Comments
* Endpoint to retrieve comments for a specific post.
* URL: /{postId}
* Method: GET
* Path Parameters:
* postId (String, required): The ID of the post for which comments are to be retrieved.
* Response:
* Status Code: 200 OK
* Response Body: JSON array containing the comments for the specified post.
