"# pulling-repo-to-local" 
echo "This project demonstrates how to  pull a online repository to your local machine using Git commands." >> README.md



1️⃣ Find the Repository You Want

Go to the GitHub repository page that you want to copy.

Example: https://github.com/username/some-project



2️⃣ Copy the Repository URL

Click the Code button (green)

Copy the URL (HTTPS is easiest for beginners)

Example: https://github.com/username/some-project.git



3️⃣ Open Terminal / Command Prompt

Navigate to the folder where you want the project to live.
Example:
cd C:\Users\user\Projects\GITHUB



4️⃣ Clone the Repository

Run the git clone command with the URL you copied:
>>
git clone https://github.com/username/some-project.git


This will create a folder named some-project in your current directory
Inside, all files from the repo will be available locally




5️⃣ Enter the Project Folder
cd some-project




6️⃣ Check the Remote
Make sure Git knows where the repo came from:
>>
git remote -v

You should see:

origin  https://github.com/username/some-project.git (fetch)
origin  https://github.com/username/some-project.git (push)




7️⃣ Pull Updates Later
If the original repository is updated, you can get the latest changes using:
>>
git pull origin main




Replace main with the branch you want to pull if it’s different.

✅ Now you have the full repository on your machine and can start working locally.