# Objective
----
Set up my Student Wiki Page in the course repository, and start the course journal.
Add links to my wiki on the Student Wiki page.
Set up Docker so that the BCB420 container can be used.

Started: January 13, 2022
Completed: January 13, 2022
Estimated time: 1hr
Actual time: 1hr

# Procedure
----
My Student Wiki Page was created following the assignment instructions. The course journal was started and links were added to the Student Wiki page. 
For the Docker setup:
1. Docker was already installed on my computer
2. The BCB420 Winter 2022 container was ran by executing the following command in my terminal:
`docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2022`
3. I went to localhost:8787 on Google Chrome and was able to login to Rstudio using the specified credentials. A test file was created in the projects directory called test.R
4. test.R was found in my local directory that was mapped to the docker directory.