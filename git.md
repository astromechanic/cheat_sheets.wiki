Authenticate remote after resetting password:
git config --global --unset user.password

Or use
git config --global credential.helper osxkeychain
And then after git pull or anything else you'll see the login prompts 

