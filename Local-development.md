# Requirements

* Node.js v24 or above. See [nodejs.org](https://nodejs.org/).
* Git. See [git-scm.com](https://git-scm.com/) or use software such as [GitHub Desktop](https://desktop.github.com/).
* [VS Code](https://code.visualstudio.com/) or another code editor of your choice.


# Setting up

* [Fork SkyGame-Planner](https://github.com/Silverfeelin/SkyGame-Planner/fork) from GitHub.
* Clone your fork to access the project files locally.
  * [GitHub Desktop](https://desktop.github.com/) makes this easy, though I personally prefer cloning through VS Code.
* Open the SkyGame-Planner project in your code editor.
* Open a terminal in your code editor and run `npm install` to install the required dependencies.

> [!TIP]
> If you're interested in making changes to the data repository, repeat above steps for [SkyGame-Data](https://github.com/Silverfeelin/SkyGame-Data/fork).

# Updating

To make sure your project is up to date, periodically follow these steps:

* Fetch and pull the latest changes from the original repository.
* Update your installed version of the `skygame-data` package by running `npm install`.

# Running locally

* Run `npm run start` to start a local development server.
* After a short build process, you can access the Sky Planner at http://localhost:4200.
* When changes to the code are saved, the project will automatically rebuild and refresh your browser.

# SkyGame-Data

The Sky Planner relies on [SkyGame-Data](https://github.com/Silverfeelin/SkyGame-Data) for most of its data.  
Running locally will use the data from the npm package [skygame-data](https://www.npmjs.com/package/skygame-data) by default, by using the version as configured in the project's package.json file.

If you want to contribute to SkyGame-Data and verify your changes locally, you can run the proxy version locally.

* In the SkyGame-Data project, run `npm run serve` to both listen for changes to the data files and serve an updated version through a local URL.
* Instead of starting SkyGame-Planner with `npm run start`, use `npm run start-proxy`. This will tell the planner to load data from the local URL.
  * If everything works correctly you can view the raw data at http://localhost:4200/proxy/everything.json
* Whenever you make changes to the data files, make sure to refresh the Sky Planner page to load the updated data.

# Quick Access

After setting everything up, starting everything becomes easier.  
Using VS Code, you can quickly access the NPM Scripts through the file explorer view.

<img width="416" height="238" alt="image" src="https://github.com/user-attachments/assets/c7afbe6a-8007-485f-863f-051e533da122" />

Now you only need to open SkyGame-Planner and press the Run button next to the `start`.  
For data contributors, open both SkyGame-Planner to run `start-proxy` and SkyGame-Data to run `serve`.

<img width="379" height="231" alt="image" src="https://github.com/user-attachments/assets/1066e789-bc65-43f9-bb00-a686ce49cf4b" />
<img width="372" height="207" alt="image" src="https://github.com/user-attachments/assets/a73a6620-145b-43c3-ad34-efeb90493e8d" />
