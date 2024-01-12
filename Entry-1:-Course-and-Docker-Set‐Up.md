# Objective

My objective is to set up my GitHub and Docker accounts for BCB420. I will also be going through the assigned papers and general course preparation.

## Timeline
Estimated time to complete: Two days

Actual time taken to complete: Around one day

Date started: January 9th, 2024

Date Finished: January 10th, 2024 

## Procedure 

**Using Wiki on GitHub**

I submitted an issue and was added to the BCB420 repository: [https://github.com/bcb420-2024/Matea_Maurice.git](https://github.com/bcb420-2024/Matea_Maurice.git). I began working on my first wiki journal entry and got comfortable with how to use wiki. To edit the current page you are on, click "edit" and to make a new page, you can click on "new page".

**Learning about Docker**

This lecture I learned about Docker. It provides a controlled environment, so if you are running your code on two different computers using docker, you won't run into the issue of your code working on one device but not on the other. This helps with reproducibility if you are sharing your pipeline with others for them to use. In addition, if you change the dockerfile and add in a new package, then you can see if your results are still as expected. If they have changed due to the new package you installed, you can still retrieve the older version of your pipeline. Therefore, docker is useful to mitigate the issues that arise with having to install new updates and versions of R. 

**Setting up Docker**

After learning about the importance of Docker, I set up the application on my computer. I installed docker desktop and I made an account with the username MAM122. Below are steps I followed and did on Windows Powershell:
* Make sure that docker desktop is open
* Specify the path you want to link the container to: `cd "C:\Users\matea\BCB420\Projects"`
* Write the docker run statement (I changed "(pwd)" to {PWD} since I am using Windows): 
>`docker run -e PASSWORD=changeit  -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024. `
* Note that there are no quotation marks around {PWD}! 
* I successfully created the new container and image from the bcb420 Dockerfile
* Make sure that the container is running, then open Chrome and search **localhost:8787**
* I logged into Rstudio using: "rstudio" as the username and "changeit" as the password

I followed the tutorial during the lecture: 
* I saved an edited test.rmd file in projects in the Rstudio file browser
* I opened a new Windows powershell tab and wrote: `docker ps` to get the id of my container (you can also do `docker container ls`)
* Stopped the container `docker stop ID` (note: there was no need to write 'container' after docker)
* Started the container again: `docker start ID`
* I opened `localhost:8787` and my edited test.rmd file was still in projects

When setting up docker I ran into the following issues and noted the following useful tips:
* There were no files under projects which I realized is because we only will see files if we have files in the folder we made on our local hard drive since we are mapping that path to the container
* If you need to delete a container, stop the container then write `docker container prune`
* One error I got was: `docker: Error response from daemon: driver failed programming external connectivity on endpoint angry_feynman (b79a6bc98f192966874caf90f40447373962e1d9c9e4183c78d804ab80e6da9a): Bind for 0.0.0.0:8787 failed: port is already allocated.` This means that port 8787 was already in use. You can free up the container by running the docker container prune command above.
* You can make a new container by changing 8787:8787 to 8790:8787 (i.e., by changing the first 8787 number to another random number)
* You can add `-d` after docker run: `docker run -d -e [...]` to be able to type more on the powershell after making the container instead of having to open a new powershell tab
* You do not have to use docker to make your R notebooks but make sure it compiles with docker and that Prof. Isserlin can run it. If you save your R files in the folder you mapped the container to then they will all be in the projects folder on the Rstudio file browser.

## Conclusion 

I was able to successfully create a new image and container from the bcb420 Dockerfile. I was excited to learn about Docker because it is important to use for the reproducibility of code. 

## Future Directions

- [ ] Go through the R basics refresher and General Course Prep
- [ ] Read through the assigned articles.
