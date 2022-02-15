# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

Image filter Web API presents way to apply filters to images and browse through images that other people have applied a filter to. Images are categorized and grouped together by the applied filter or by the user who uploaded the image. While anyone can browse through the images, only registered users are able to upload and apply filters to images. Registered users also have the capability to delete or modify images they, and only they, have uploaded. The API could be a part of larger system for people to either to create meme images or to host images. The API would be responsible for the handling of user data and images, while a different component would be responsible for displaying them.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*\
The API allows users to apply filters to images they have uploaded. Each filter has a name and a digital image processing pattern. Digital image processing pattern is the algorithm which is applied to the image when user chooses to use the filter. Each image is categorized by the filter used. Each filter is equivalent to only one category. Each category can have 0 or more images. One image can only have one category. Each user has a profile. The profile shows their username, how many images they have uploaded, and show all the images they have uploaded.

![](https://raw.githubusercontent.com/wiki/larikuistio/PWP/img/dl1_diagram.jpg)

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients or services that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

One service could be a create-a-meme site where user can easily apply meme filters to images. The service would send the image and the chosen filter to the API, which would then apply the filter to the image and return the result back to the service.
Second service could be an image sharing site in the style of pastebin but for images, if given the option that the user can upload an image without applying a filter to it. The API would then handle the uploading and storing of images, while the service would be responsible for displaying the images.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---


#### Example 1 - iLoveIMG API
One example of an API with similar functionality is the [iLoveIMG API](https://developer.iloveimg.com/). The API consists of 4 basic request instructions; "start task", "upload", "process" and "download". "start" and "download" use GET requests and "upload" and "process" use POST. The API uses tokens for authentication.

The start resource assigns the user a task id and a server that they will use for futher requests. Upload allows the user to upload images to the server for processing. Process allows the user to process the uploaded images, the supported operations are resizeimage, cropimage, compressimage, convertimage, watermarkimage, repairimage and rotateimage. Finally, download allows the user to download the processed images. The API also has an additional resource called "task" that gives information about the tasks status.

#### Example 2 - Meme Maker API
[Meme Maker API](https://mememaker.github.io/API/) allows users to pick from a collection of memes or post their own.

It supports 6 different functionalities. "GET all memes" uses a GET method to retrieve the top 24 results page wise. "POST a new meme" uses POST to add new memes to the database, and it requires authentication. "GET particular meme" uses GET to get details of a particular meme based on its ID. "UPDATA an existing meme" uses PUT to update a meme that already exits in the database, it also requires authentication. "GET submissions" uses GET to get the latest 24 submissions page wise or all submissions for a given meme ID. "POST a new submission" uses POST to add a new submission for a particular meme.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:-----:|:-----:|:-----:|
|Related work & diagram|Lari Kuistio|1.5 h| 
|API Description, Main concepts and relations, API uses|Saku Salo|3.5h| 
|||| 
|||| 
|||| 