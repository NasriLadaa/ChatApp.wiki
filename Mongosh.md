# Connecting with mongosh

Follow these steps to connect to your MongoDB cluster using mongosh.

## Step 1: Click "Connect"
1. Open your MongoDB Atlas dashboard.
2. Click on the **"Connect"** button.
![cluster](https://github.com/NasriLadaa/ChatApp/blob/main/docs/image3.png)

## Step 2: Choose Shell
1. Select **Shell** as your connection method.
![chooseShell](https://github.com/NasriLadaa/ChatApp/blob/main/docs/image5.png)

## Step 3: Choose Your System Configuration
1. Choose the following options:
   - **I don't have MongoDB shell installed.**
   - **Windows**
   - **Install from .Zip.**
   - Click **Download mongosh**.
   
   We will come back to the connection string in a later step.

![connectToCluster0](https://github.com/NasriLadaa/ChatApp/blob/main/docs/image6.png)

3. After downloading, click **Done**.

## Step 4: Download mongosh and Unzip
1. Once the download is complete, unzip the mongosh file.
2. Save the extracted files in a specific, safe location on your computer.

## Step 5: Define Path Variable `$PATH` (Windows Only)
1. Press **Windows + S** to open the search bar.
2. Search for **env**.
3. Click on **"Edit the system environment variables"**.
4. In the **System Properties** window, click on **Environment Variables**.
5. Under **System Variables**, find **Path**, and click **Edit**.
6. Add the path to the unzipped mongosh folder, including the **bin** folder (this is where the `mongosh.exe` file is located).


![EnvVar](https://github.com/NasriLadaa/ChatApp/blob/main/docs/image7.png)


![EnvVar1](https://github.com/NasriLadaa/ChatApp/blob/main/docs/image8.png)


![SysVar](https://github.com/NasriLadaa/ChatApp/blob/main/docs/image9.png)

![EditPathVar](https://github.com/NasriLadaa/ChatApp/blob/main/docs/image10.png)

## Step 6: Connect to Your Database Cluster
1. Once mongosh is installed, copy the connection string from the MongoDB Atlas dashboard.
2. Open your **Command Prompt**, **Terminal**, or **Git Bash**.
3. Paste the connection string and press **Enter**.


![copyConnectionString](https://github.com/NasriLadaa/ChatApp/blob/main/docs/image12.png)

![ConnectionStr](https://github.com/NasriLadaa/ChatApp/blob/main/docs/image11.png)

## Inside the project (server folder)
To fill password inside the project/server/.env, Go to Atlas account -> Database Access -> Set (Admin password) and use it in your project. You can get the connection string by clicking on connect -> Driver. Then copy and use that connection string inside config/mongoose.config.js

![ConnectionStr](https://github.com/NasriLadaa/ChatApp/blob/main/docs/image14.png)

![ConnectionStr](https://github.com/NasriLadaa/ChatApp/blob/main/docs/image15.png)


You should now be connected to your remote MongoDB database!
