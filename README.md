Files
1. merge_ours.sh
2. gpsuo.sh
3. del_branch.sh
4. git_shortcuts.sh

### merge_ours.sh
```bash
# File creation date: 2026-02-08

function merge_ours(){
  # Author: Gabriel Hofer
  # Modified: 2026-01-30
  # $1 -- feature branch
  # $2 -- dst branch
  while true; do

    read -p "Enter feature branch: " FEATURE
    read -p "Enter destination branch: " DESTINATION
    printf "$FEATURE\n"
    printf "$DESTINATION\n"

    git checkout $FEATURE
    git pull
    git merge -s ours $DESTINATION
    git checkout $DESTINATION
    git merge $FEATURE
    git push

    printf "Deleting feature branch: $FEATURE\n"
    # Delete the local branch (safe mode): 
    #   This command (-d flag) only works if the branch 
    #   has been fully merged into the current head.
    git branch -d $FEATURE

    # To delete the branch from the remote 
    # repository (commonly named origin), 
    # you use the git push command with the --delete flag. 
    git push origin --delete $FEATURE

    ## read -p "Enter new branch info: " DETAILS
    ## NEW_FEATURE="$(DATE +%Y%m%d)"
    ## echo $NEW_FEATURE
    ## git checkout -b "$NEW_FEATURE_$DETAILS"
    ## git push --set-upstream origin "$NEW_FEATURE_$DETAILS"

    read -p "Press Enter to continue" CONTINUE
    j
    read -p "Merge again? (Y/n): " AGAIN
    if [[ "$AGAIN" != "Y" ]]; then
      echo "Exiting."
      return 1
    fi 
  done

}
```

### gpsuo.sh
```bash
gpsuo () 
{ 
    BRANCH_NAME="$(git branch | grep \* | awk '{print $2}')";
    echo "current BRANCH_NAME: $BRANCH_NAME";
    sleep 3;
    git push --set-upstream origin $BRANCH_NAME
}
```

### del_branch.sh
```bash
del_branch () 
{ 
    # https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-locally-and-remotely
    read -p "Branch name: " BRANCH_NAME;
    git branch -d $BRANCH_NAME;
    git push origin --delete $BRANCH_NAME
}
```

### git_shortcuts.sh
```bash
alias ga='  git add . '
alias gc='git commit -m "$(date)" '
alias gt="  echo ghp $token10 | xclip -selection c " # token7 (repo, workflows)
alias gp='  git push '
alias psh=' ga ; gc ; gt ; gp ; '    
#alias gg='  git_commit_msg ; mc ; ga ; gc ; gt ; gp ; ' 
#alias psh=' mc ; ga ; gc ; gt ; gp ; ' 

#---------------------------------------------------------

alias gd='  git diff '
alias gst=' git status '
alias gsc=' git branch --show-current '
alias gs='  git switch '
alias gr='  git reset HEAD^ '
alias gl='  git log origin/backtest..HEAD'
alias g1='  git branch --all '
```

### j.sh
```bash
# file creation date: 2026-02-08
j () 
{ 
    # Author: Gabriel Hofer
    # File Created: 2025-01-01
    clear -x;
    if [ -d .git ]; then
        echo -e "---------------- GIT BRANCHES -------------";
        git branch --list
    fi;
    echo -e "-------+-------- FILES --------------------";
    i=1;
    for f in *;
    do
        if [[ -f $f ]]; then
            if [[ -x $f ]]; then
                if [[ $f == "main.sql" ]]; then
                    printf "\e[1;35m  %-4s | %-4s \e[0m\n" "f$i" "$f";
                else
                    printf "\e[1;36m  %-4s | %-4s \e[0m\n" "f$i" "$f";
                fi;
            else
                printf "\e[1;36m  %-4s | %-4s \e[0m\n" "f$i" "$f";
            fi;
            alias "f$i"=" vi '$f' ";
            i=$((i+1));
        fi;
    done;
    echo -e "-------+-------- DIRS ---------------------";
    i=1;
    for f in *;
    do
        if [[ -d $f ]]; then
            printf "\e[1;33m  %-4s | %-4s \e[0m\n" "d$i" "$f";
            alias "d$i"=" cd '$f' ; j ";
            i=$((i+1));
        fi;
    done
    echo
    git status
}
```
