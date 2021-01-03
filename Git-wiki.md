# Quick Guide to Using Git
[[1. What is VCS?|What is VCS?]]  
[[2. Benefits of using VCS|Benefits of using VCS]]  
[[3. What is Git?|What is Git?]]
[[4. Distributed Version Control System|Distributed Version Control System]]
[[5. Three States, Three Trees|Three States, Three Trees]]
## What is VCS? 
A Version Control System, short **VCS**, is a system that records its changes to a file or a set of files over time, so that you can recall specific **versions** later.  
* It is also called a Source Control System because in the context of software development, it is used to track and provide control over changes made to **source code**. Of course, it can also be used for maintaining documentation and configuration files of any kind. For example, for CI systems and CD pipelines.  
* A Version Control System allows us to revert selected files back to your previous date, revert the entire project back to your previous date, compare changes over time, see who last modified something that might be causing a problem and who introduced an issue. When you lose files, you can easily recover to an earlier date.  
## Benefits of using VCS  
* **Collaboration** - when we want to work on automating tests as a whole team, which means testers and developers, much of the collaboration, communication and documentation happens in the Version Control System of that specific project. Commit messages, pull requests, code reviews, comments, improvements and so on, the Version Control System contains the automation frameworks and the team’s whole working history and thus is a precious **artifact**.  
* **Pipeline for CI/CD** - pipeline for continuous integration, deployment, and delivery. Without version control in place, it would be quite challenging or nearly impossible to integrate your test automation code into a pipeline. Tools like Concourse CI, Jenkins, Bamboo, Travis CI, Circle CI, just to name a few, have built-in support for source control sold at one can check out and run the automation code any time, where and when it is needed.  
* **Early Testing** - running and testing an application locally from a freshly implemented feature branch in a document container, creates a fast feedback within a team and makes testing a matter of course for everyone and not just the tester.  
* **Learning** - learning source control concepts and strategies is a gateway to other technical skills that are valuable for test automation. An example would be bash scripting for creating a Jenkins file for pipeline integration.  

## What is Git?  
Git is one out of many version control systems, but it is probably the most well-known and used one these days. This because it version controls the Linux kernel and the huge popularity of GitHub, GitLab, and Bitbucket.  
* Git arose out of the Linux development community, and in particular Linus Torvalds who invented it in 2005. It has matured and evolved a lot since then.  
* The major difference between Git and other version control systems is the way Git thinks about **data**.  
* Other version control systems like Subversion and PerForce think of the information they store as a set of files, and the changes made to each single file separately over time.  
* Git is very different to this. **Whenever you create a new commit, Git takes a picture, a so-called _**snapshot**_, of all your files.**  
* By taking a **Snapshot**, Git creates and compresses and stores **three objects**.  
  > * The snapshot itself, also called the **Tree Object**  
  > * The file or files which have to be versioned, called the **Blob Object**  
  > * The **Commit Object**  
* The **snapshot object** holds a reference to the compressed file objects (**blob objects**) and the **commit object** holds a reference to the snapshot.  
* To be efficient, if the already existing files didn't change when committing something, Git simply adds the **hash** of the compressed files, blob objects to the new **snapshot**.  
* If the already existing files have changed, Git compresses these changed files, stores them, and adds the **hash** of these compressed files to the new **snapshot**.  
**Simply said, Git is a file based key value store.** You can insert any kind of content and get back a **unique key**. Every object in Git can thus be uniquely identified and referenced by its key. This key is called a **hash** or **SHA-1 hash**. So in nutshell, **whenever Git creates one of these 3 objects, it is checksummed with a so-called SHA-1 Hash**.  
* The hash itself is composed of 40 hexadecimal characters, 0-9 and A-F, and calculated based on the content of the object. For example,
  > 24b9da6552252987aa49b52f8696cd6d3b00373  
* So, we have the well-known **commit hash**, the **snapshot hash** and the **file hash**. With that mechanism in place, Git has **integrity**, which means it is impossible to change anything without Git knowing about it.  
## Distributed Version Control System
Git is a **distributed version control system**, short **DVCS**, which means that every committer on a project has always a copy of the whole repository on their machine. So, one can commit to the Git file system also in offline mode.  
* Other version control systems, like Subversion or CVS, have a **centralized repository model**, and they're called **centralized version control systems**. They have a **single database** in place on a server and you need to be online and connected to it in order to be able to commit.  
## Three States, Three Trees
Git has three main states, also called trees, that your files can reside in.  
 > * _Modified or newly created data_ is living in the **Working Tree**. This is the place where your actual files, which you can see, are on your desk.  
 > * _Staged data_ that you have marked a search, which then goes into your next potential commit, lives in the **Staging**, or also called **Index Tree**. You can also see this tree as a kind of packaging station for your files. In reality, this is nothing else but a simple **binary file**.  
 > * Finally, there is the _commit data_, which goes into the **object store**, also called the **Local Repository Tree**.  