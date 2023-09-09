### Part 1: How To Clone Remote Repository?
### Part 2: How To add Feature to Master Branch?
            a. Pull latest update from the branch using command: 
               $ git pull
            b. Create a feature branch using command:
               $ git checkout -b Feat_00(x)/(feature name or details master)
               where: (x) is the feature number.
                      (feature name or details) is the feature name or details.
            c. Check the current selected branch using command (Note: there is * before the branch name of selected branch):
               $ git branch 
            d. Perform your updates in the source code
            e. To get files modified run the command:
               $ git status
            f. To check the different changes made:
               $ git diff
               Note: just press "q" to exit difference
            f. To add modified files to staging run:
               $ git add (path of the file)
               example: git add app/src/main/java/com/example/lifecompass/fragments/ExpenseFragment.java
            g. To remove file from staging run:
               $ git restore --staged
            h. To commit run the command:
               $ git commit -m "add your message here"
            i. To merge the feature branch, checkout the target branch (e.g. master):
               $ git checkout master
               Double check current branch with: 
               $ git status
            j. Check branches created with: 
               $ git branch                 
            k. Merge branch with: 
               $ git merge (branch name)
               example: $ git merge Feat_001/Master_Entry_View_details
            l. To commit to remote repository use:
               $ git push
            m. To delete the feature branch run:             
               $ git branch --delete (branch name)
               example: $ git branch --delete Feat_001/Master_Entry_View_details
       
       