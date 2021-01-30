Welcome to the Firmware Team!
=============================

1. What we do
2. Hardware we use
3. Software we use
4. Step-by-step guide to running the codebase for the first time
5. Workflow
6. Extra readings and references

# 1. What we do
We are the firmware subteam, part of the UBC Sustaingineering Electrical Team. If you are new to Sustaingineering, check out the [Welcome Package](https://www.notion.so/New-Members-Welcome-Package-e123fe8c05df43fcabc8b73b2d4f7640). 

The firmware team is working on the Enicalsa Solar Pumps project, trying to collect data on the operation of solar-powered water pumps to monitor their function and allow engineers to detect and fix issues rapidly.

![An example of a solar-powered water pump that Benito is responsible for](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/48b6fb1b-7191-48b7-8755-9e18c63b1f60/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210130T215718Z&X-Amz-Expires=86400&X-Amz-Signature=499d77e7d313911427eb1638ecaabc911707a20ff5ea03e486fffeac67029ddf&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22){:height="350px" width="200px"}

We are using microcontrollers to read data from sensors and relay the information back to a server, where the data is uploaded to the internet. This document will help you understand the software and hardware we use to do this, and put you on your way to contributing to this project.

# 2. Hardware we use
## 