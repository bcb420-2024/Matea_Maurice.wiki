# Objective

My objective is to set up my GitHub and Docker accounts for BCB420. I will also be going through the assigned papers and general course preparation.

## Timeline
Estimated time to complete: Two days

Actual time taken to complete:

Date started: January 9th, 2024

Date Finished: 

## Procedure 

**Using Wiki on GitHub**
I submitted an issue and was added to the BCB420 repository: [https://github.com/bcb420-2024/Matea_Maurice.git](https://github.com/bcb420-2024/Matea_Maurice.git). I then began working on my first wiki journal entry and got comfortable with how to use wiki. To edit the current page you are on, click "edit" and to make a new page, click "new page".

**Learning about Docker**
This lecture I learned about Docker. It is provides a controlled environment, so if you are running your code on two different computers using docker, you won't run into the issue of your code working on one device and not the other. This helps with reproducibility if you are sharing your pipeline with others for them to use. In addition, if you change the dockerfile and add in a new package, then you can see if your results are still as expected. If they have changed due to the new package you installed, you can still retrieve the older version of your pipeline. Therefore, docker is useful to mitigate the issues that arise with having to install new updates and versions of R. 

**Setting up Docker**
After learning about the importance of Docker, I set up the application on my computer. I installed docker desktop and I made an account with the username MAM122. Since I am using Windows, I changed (pwd) to {PWD} to make the container in docker: docker run -e PASSWORD=changeit  -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024. Note that there are no quotation marks around {PWD}! I opened docker desktop, then in Windows Powershell (command line) I typed in cd [path] and replaced path with the path to the directory I will keep all my code for BCB420. Then, I pasted that line of code(docker run [...]) and successfully created the container in docker. A pop-up did appear and I just clicked allow access to all. 

I opened chrome and typed localhost:8787. I found that there were no files under projects. I also found that the tag for the container was Winter 2022 not Winter 2024. I deleted the contained for Winter 2022, and made the container for Winter 2024. However, I could not access the container using localhost:8787 on Chrome. I got this error: `docker: Error response from daemon: driver failed programming external connectivity on endpoint angry_feynman (b79a6bc98f192966874caf90f40447373962e1d9c9e4183c78d804ab80e6da9a): Bind for 0.0.0.0:8787 failed: port is already allocated.` This means that port 8787 was already in use which was odd since I deleted that container. However, I tried the same command but changed 8787:8787 to 8790:8787. 



Notes: To stop the container, go onto powershell, type docker container ls, then docker container stop ID


## Conclusion and Future Directions


