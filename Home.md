# Data for analysis

git log and git show are useful commands for analyzing repository history. Here's a brief overview of how each command can be used:
* git log: This command displays the commit history for a repository. It shows information about each commit, such as the commit hash, author, date, and commit message. You can customize the output to include more details or use options to filter the commits shown. 

* git show: This command shows the changes introduced by a specific commit. It includes the diff of the changes, as well as the commit message and other metadata. You can use it by specifying the commit hash you want to examine. For example:

`git log --pretty=format:"%h , %an, %ar , %s" -100`
![image](https://github.com/user-attachments/assets/59fa0ffa-ca8e-43ed-ae3a-6af6074d71b6)

`git log --pretty=format:"%h - %an, %ar : %s" -100`
![image](https://github.com/user-attachments/assets/ffc912d6-16bb-47e3-b95f-b7262227e44c)

`git log --pretty=format:"%h - %an <%ae>, %ad : %s" --date=iso -100`
![image](https://github.com/user-attachments/assets/b9d39f58-e8ab-487d-8a6f-987eb56dab86)

`git show --name-only --oneline -100`
![image](https://github.com/user-attachments/assets/e08778cb-19f6-47d1-bcbf-0756ab6ffd48)
