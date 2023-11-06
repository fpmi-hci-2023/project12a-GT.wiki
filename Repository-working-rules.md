## **main** branch - stable version of code (tested in prod)
## **production** - version with latest changes tested from dev
## **development** - latest version
## **feature-_feature\_name_** - branch to store during development code

# General workflow
1.  create the branch with the name pattern **feature-_feature\_name_** from main
2.  develop the feature
3.  merge **feature-_feature\_name_** to development branch to test with latest code version
4.  if allright - merge **feature-_feature\_name_** to production, run the deploy process
5. if allright - merge branch production to main