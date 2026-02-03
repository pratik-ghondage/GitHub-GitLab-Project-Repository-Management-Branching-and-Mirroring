# GitHub & GitLab Project: Repository Management, Branching, and Mirroring

In this project, I performed two practical tasks to understand real-world version control workflows using GitHub and GitLab.  
The goal was to practice repository creation, branching, pull requests, and repository mirroring between platforms.

## Task 1: GitHub Repository Setup and Collaboration Workflow

![S](./images/Task1.png) 

### Objective
- Create public and private repositories on GitHub  
- Work with branches locally  
- Push changes and merge them using Pull Requests
- 
![S](./images/A1.png)

### GitHub Branching

- User clones GitHub private repo  
- Creates `dev` branch locally  
- Commits files (`index.html`, `README.md`)  
- Pushes `dev` branch to GitHub  
- Raises Pull Request (PR)  
- Merges `dev` → `main`  

**Flow direction is correct:**  
User → GitHub → PR → main
## Part 1: GitHub Tasks

### Subtask 1: Repository Setup

I started by creating two repositories on GitHub:

- A private repository named `Pratik-Private-repo`
- A public repository named `Pratik-Public-repo`

Both repositories were initialized with a `README.md` file.

**GitHub repositories creation**

### Subtask 2: Local Development

Next, I cloned the private repository on my local system using HTTPS:
```bash
git clone https://github.com/pratik-ghondage/Pratik-Private-repo.git
```
After cloning, I created a new branch named `dev`:

```bash
git checkout -b dev
```
Inside the repository, I created an `index.html` file with the following content:

```
<h1>This is index.html file with the first commit</h1>
```
Then I staged and committed the changes:

```bash
git add .
git commit -m "First commit"
```
After that, I updated the `README.md` file by adding this text:

```text
This is Readme.md file with second commit
``` 

And committed it again:

```bash
git add .
git commit -m "Second commit"
```
![S](./images/Screenshot%202026-02-03%20123559.png) 

### Local Development and Commits


### Subtask 3: Collaboration Workflow

Once the changes were committed on the `dev` branch, I switched back to the `main` branch and pushed the `dev` branch to GitHub:
```bash
git checkout main
git push origin dev
```
![S](./images/first_pull.png) 

Then, from the GitHub UI, I raised a Pull Request (PR) to merge the `dev` branch into the `main` branch.

![S](./images/pull%20request.png) 

### Pull Request Creation and Merge

**Become a member**

After reviewing the changes, I merged the pull request successfully.  
Once merged, all the files from the `dev` branch were reflected in the `main` branch.

![S](./images/merge.png) 

**PR merged successfully**

---

## Task 2: GitLab Repository Setup and GitHub Mirroring
![S](./images/Task2.png) 

### 📌 Objective
- Create a private repository on GitLab  
- Clone it locally using SSH/HTTPS  
- Configure GitHub as a mirror repository  
![S](./images/A2.png) 

### GitLab → GitHub Mirroring

- User clones GitLab private repo  
- Commits and pushes changes to GitLab  
- GitLab push-mirrors changes to GitHub automatically  

**➡️ Flow direction is correct:**  
User → GitLab → (Mirror Push) → GitHub

## Part 2: GitLab Tasks

### Subtask 4: GitLab Repository Setup

I created a private repository on GitLab with the following details:

- **Project name:** `Gitlab-Private-Project`  
- **Group:** `Pratik-ghondage`  
- **Visibility:** Private  
- **Initialized with:** `README.md`  
![S](./images/gitlab%20first.png) 
**GitLab private repository creation**

Then, I cloned the repository locally:

```bash
git clone https://gitlab.com/pratik-ghondage-group/gitlab-private-project.git
```
I created a simple project structure:
```bash
src/app.py
docs/guide.md
```

![S](./images/Screenshot%202026-02-03%20124810.png) 
**Project structure creation**

### Subtask 5: Repository Mirroring

To set up repository mirroring, I first generated a GitHub Personal Access Token.

**Path followed:**

GitHub → Profile → Developer Settings → Personal Access Tokens (Classic) → Generate Token

⚠️ This token is visible only once, so I saved it securely.

Next, in GitLab:

- Opened **Project Settings**  
- Navigated to **Repository → Mirroring repositories**  
- Clicked **Add New**  
- Set mirror direction to **Push**  
- Provided GitHub repository URL, username, and token 
![S](./images/mirror.png)  
**GitLab mirror configuration**

### Pushing Changes and Verification

After configuring the mirror, I committed changes in GitLab:

```bash
git add .
git commit -m "First commit to gitlab"
git push origin
```
I first verified that the files were successfully updated in GitLab, and then checked the GitHub private repository.

The changes were automatically reflected in GitHub, confirming that the mirroring setup worked correctly.
![S](./images/gitlab%20push.png) 

**Verification in GitLab**

![S](./images/github%20replica.png) 

**Verification in GitHub**

---

## ✅ Conclusion

Through this project, I successfully completed both tasks:

- Practiced GitHub branching and pull request workflows  
- Learned GitLab repository creation and mirroring  
- Understood how cross-platform repository synchronization works in real projects  





