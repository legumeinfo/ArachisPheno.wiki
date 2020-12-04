There is now a master branch and application-specific branches (currently arachispheno and medicpheno). For changes common to all applications, use the master branch. For application-specific changes, use that application's branch.

### Changes to all applications

1. Switch to the master branch,

`git checkout master`

2. Make the changes.

3. Commit and push as usual

`git add <files>`  
`git commit -m "Commit message"`  
`git push`

Then, for every affected branch,

4. Switch to that branch

`git checkout <xxxpheno>`

5. Rebase to the master branch, and push

`git rebase master`  
`git push`

### Changes to a single application

1. Switch to your application's branch, for example

`git checkout arachispheno`

2. Make your changes.

3. Commit and push as usual

`git add <files>`  
`git commit -m "Commit message"`  
`git push`