### Part 1: How To Clone Remote Repository?
            a. git init
            b. git clone https://github.com/rtatzs/My-Portfolio.git
            c. git pull 

### Part 2: How To add Feature to Master Branch?
            a. Select source branch using command:
               $ git checkout master
               Note to check the list of branches run: 
               $ git branch
            b. Pull latest update from the branch using command: 
               $ git pull
            c. Create a feature branch using command (Note: This will branch from current selected branch):
               $ git checkout -b Feat_00(x)/(feature name or details master)
               where: (x) is the feature number.
                      (feature name or details) is the feature name or details.
            d. Check the current selected branch using command (Note: there is * before the branch name of selected branch):
               $ git branch 
            e. Perform your updates in the source code
            f. To get files modified run the command:
               $ git status
            g. To check the different changes made:
               $ git diff
               Note: just press "q" to exit difference
            h. To add modified files to staging run:
               $ git add (path of the file)
               example: git add app/src/main/java/com/example/lifecompass/fragments/ExpenseFragment.java
               To add all files run:
               $ git add --all        
            i. To remove file from staging run:
               $ git restore --staged
            j. To commit run the command:
               $ git commit -m "add your message here"
            k. To merge the feature branch, checkout the target branch (e.g. master):
               $ git checkout master
               Double check current branch with: 
               $ git status
            l. Check branches created with: 
               $ git branch                 
            m. Merge branch with: 
               $ git merge (branch name)
               example: $ git merge Feat_001/Master_Entry_View_details
            n. To commit to remote repository use:
               $ git push
            o. To delete the feature branch run:             
               $ git branch --delete (branch name)
               example: $ git branch --delete Feat_001/Master_Entry_View_details
       
       