Assuming a Github account has been setup already and ssh keys have been setup (ssh-keygen copy id_rsa.pub to github account)

Check `git config -l` if it has been setup, if not do:

git config --global user.name username
git config --global user.email email@address.com

# New Repository

1. Go to github and create a new repository.

2. It will give you and option to `ssh` clone the repository - copy this link

3. Go the folder you want to use on your local machine and paste the following:

```
git clone ssh_clone_address
```

4. Try `git remove -v`

5. Make add files

6. Do `git status` do see the changes

7. Do `git add .` to add all changes

8. Do `git commit -m "comment"`

9. Do `git push`

# Existing Repository

git remote add https://github.com/bbdev18/sebowatest.git

won't work
git push origin master 

git push --set-upstream origin master


