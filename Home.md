# Information Security Knowledge, Training, and Educational Resources Wiki

## Table of Contents

1. [Introduction](https://github.com/djchateau/ISKTER/wiki#introduction)
2. [Contributing](https://github.com/djchateau/ISKTER/wiki#contributing)
   1. [How to Contribute](https://github.com/djchateau/ISKTER/wiki#how-to-contribute)
   2. [Formatting Guidelines](https://github.com/djchateau/ISKTER/wiki#formatting-guidelines)

## Introduction

Welcome to the ISKTER Wiki! This will contain any relevant information to help document any useful information related to this project.

## Contributing

### How to Contribute

If you'd like to add a resource to this growing list, please do the following:

1. Fork the repository.
   
   ![image](https://github.com/user-attachments/assets/6d220f39-ab98-49d3-b198-4c44f2da4ae4)
   
   ![image](https://github.com/user-attachments/assets/508f9ce3-09a7-47c3-9d4e-5373b89ddc98)
   
2. Clone the repository from the one you forked.
   
   ```shell
   git clone https://github.com/github_username/ISKTER.git
   ```
3. Change directories into the repository.
   
   ```shell
   cd ./ISKTER
   ```
   
4. Create a new branch with your username here on GitHub and checkout the branch.
   
   ```shell
   git checkout -b github_username
   ```

5. You'll need to also set your upstream for this new branch using the following command:
   
   ```shell
   git branch -u origin/github_username
   ```
   
6. Add the resource link you'd like to share into the `README.md` file.
   
   If you have multiple resources being added or you're making a lot of changes in the file, , don't use `-m` to bring up your default editor used by git and document each change on a separate line starting with a `- `.
   
7. Once you've updated the `README.md` file with the appropriate resources, add the file to be committed.
   
   ```shell
   git add README.md
   ```
   
8. Commit the change.
   
   ```shell
   git commit -m "Added the best text editor, vim."
   ```
   
9. Push your change back to your repository on GitHub.
   
   ```shell
   git push
   ```
   
10. Create a pull request on GitHub.

   ![image](https://github.com/user-attachments/assets/c5c44a97-e517-4c7a-90bc-87bd7d53db9d)

11. Be sure to indicate in the title what was done very briefly and then detail what you added and any additional changes you made. Be sure to set **Allow edit by maintainers** is checked in case I need to correct any small/minor typos or mistakes that could arise during the pull request or **_the pull request will be reject_**.

   ![image](https://github.com/user-attachments/assets/bc7331da-9f05-4bb9-bdb0-5bdb56b05f59)

12. Once I receive the request, I will review it as soon as I am able to. If you have any questions, feel free to reached out to me on my various social media accounts so I can help clarify anything I left ambiguous or you feel like you didn't understand.

### Formatting Guidelines

Please follow these guidelines when formatting the resource being linked.

```text
- [Title of Resource](https://url_of_resource): Very brief description explaining the resource being sure to note what others should be sure to look for.
```

Categories are marked with a Heading 2 using `##` and sub-categories using a Heading 3 `###`.

If the resource does not fall into the given sub-categories currently available, create a new one and place it into the appropriate category, making sure that it's placement is in alphabetic order to other sub-categories within that category. If neither sub-categories or categories available fit where the resource should be, create a new category. Be aware that I may move the categories around or shift them into sub-categories to better organize where they make sense.

Avoid linking to a given file directly and instead link to the resource's website or GitHub/GitLab project page.