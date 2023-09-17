# Ku-polls Domain model
![](https://media.discordapp.net/attachments/1015643820240675077/1152975772907225128/Domain_model.png?width=2160&height=668)
The image show how model relate to each other.
* User:(django.contrib.auth.User) user can vote in ku-polls
* Vote: store each question is voted by users
* Choice: choice of ku-polls's question
* Question: ku-polls's question
## Relation
* `User` can vote 1 vote for each `Question`
* `Vote` contain a `user` and `choice`
* `Choice` can only in one `question`
* `Question` is one-to-many with `Choice`, One question has many Choice