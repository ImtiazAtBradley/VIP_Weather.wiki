# !! In-Progress Notice: !!

**This document is currently a work-in-progress. Some sections may be blank or missing links or other information. Bear with us while we get it together!**

# Overview

This document describes the engineering decisions, and details behind the weather station, in what I hope to be an exhaustive list. And if you find yourself editing this document for those to follow you, please share as much of your design decisions and knowledge as possible. Keeping up documentation is the biggest part in making big projects like this accessible to new, and returning contributors alike. 

Be a good developer, pay the gift of information forward, and give credit to your contributors :)

> **Information Accuracy Disclosure:** This document is written by students, and is bound to contain a mistake here and there. If you are aware of a technical, or grammar error please reach out or make a PR fixing it. This is designed to be an evolving document, and it really helps when everyone shares their knowledge to make it better. 

# Abstract

The bradley weather station is a project realized and maintained by the ECE398 class in the Bradley University electrical engineering department. This project was started in the sprint of 2024 by the second-ever group of ECE 398 Vertically Integrated Projects students at Bradley University. The weather station aims to be an exercise in both hardware, software, and manufacturing as it relates to the field of electrical engineering and as a project, holds something for beginners, up to experts. 

Eventually, this weather station will be accessible by all student on campus, and will have a public API available to all who want to use it. The goal of this project is to not only provide a service to the students on Bradley University's campus, but also have a long-term support project within the ECE 398 group that is easy to dip in and out and work on as time goes on. Furthermore, it's our hope that other classes can use the data provided by the weather station as test data, or otherwise help learning experiences. 

# About This Document

The goal of this document is to teach you, the reader, everything you could possibly need to know about the Bradley University weather station, and it's development. This document will probably be updated with every major release of the weather station, and new features (every semester or so). More up-to-date instructions and details *should* be made available in the README.md in the root of this project, with the particular branch that is being worked on. 

Also, part of the documentation is the source code itself. There are lots of comments, function descriptions, file descriptions, etc. That are going to help *tremedously* in understanding the software at hand. It is **highly** encouraged to look through that source to get a firm understanding of this project. This document alone, without that source, would not be enough to fully understand this project.

**Structure**

First, this document will go into extreme detail of the requirements, assembly, and setup instructions for the **whole** project, hardware and software, including assembly of the weather station itself and the parts and electrical connections needed. 

Next, this document will go into detail behind the engineering of the weather station itself, design decisions that were made, and the various technology that makes this thing tick. This document will also go into a description of the parts that were used, and why, as well as an overall introduction to the project itself.

# Technologies Used

The BU Weather Station project is a mix of web, embedded, and server technologies used to make the project work, from user to hardware. Below, I'll describe some of the technologies/software/frameworks we used to make this project happen, and a brief description of what they do:

## GitHub

![Github Logo](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/github.png)

**What it is:** [Github](https://www.github.com) is a online platform for hosting [git](https://git-scm.com) projects as "[repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)" online, so it's easy for you, and all the people you work with, to access your code. It's free for individual users and boats both public and private hosting for your code bases. Use this tool if you have code that you would like to share with other people, and you don't have your own server to host it on.

>NOTE: The "git" in "GitHub" refers to a separate entity, which is described below. "git" is the tool, "GitHub" is the website where project can be stored (or "hosted"), using that tool.

**How BU Weather Station Uses it:** GitHub is the platform which us on the BU Weather Station team hosts our code, and how we collaborate with each-other easily without having to physically share files (like on a hard drive or usb storage device). Everything is done easily through the internet.

***You're reading this very wiki page on GitHub!***

## Git

![git logo](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/git.png)

**What it is:** [git](https://git-scm.com) is a [version control tool](https://en.wikipedia.org/wiki/Version_control), used for tracking versions of code, across multiple users, and combining those versions into a single source of truth using the ideas of: "branches", "merging", and "commits."

Have you ever been working on a word document, and realized that you actually liked the version you had yesterday at 10:49pm? Well, that's the problem version control serves to solve. In software, you typically have a folder which contains a bunch of files. You change those files, and well... you make code, right? Well, as software developers, we go through lots of different versions, test many different things, and write a bunch of temporary testing code. If you, as a developer, make an extreme change and find out it does not work, you do not want to go through 10 different files and hundreds of lines of code to change everything back, if you get it changed back correctly.

Version control solves this: you "commit" code when you are at a stopping point, and git saves the changes you made so that you can go back to them whenever you want. You can "branch" off at any particular point, and work on something without effecting another copy of your code, and when you are happy with your changes, you can "merge" it back in. 

That last paragraph is what makes git special, and so popular. The idea of "commit", "branch" and "merge" was revolutionary, and set the standard for how we develop software now. 

> Another popular source control software is called "[Subversion](https://subversion.apache.org)." It works a little differently than git, but is used more commonly outside of software development, in places like [ECAD](https://en.wikipedia.org/wiki/Electronic_design_automation) or [MCAD](https://en.wikipedia.org/wiki/Computer-aided_design) projects.

There is far too much to say about version control to say it all here, so I would recommend going out and seeing how to use it. The git client(s) I recommend to those using this particular project are:

> NOTE: A "git client" is a piece of software that makes it easy to use version control, and gives you a graphical user interface for what is normally a bunch of commands.

- [Fork](https://git-fork.com) - Paid
- [GitKraken](https://www.gitkraken.com) - Paid (for private repos)
- [GitHub Desktop](https://desktop.github.com/download/) - Free (doesn't have as many features, great for beginners)
- [Other alternatives](https://git-scm.com/downloads/guis) recommended by git themselves

**How BU Weather Station Uses it:** The BU Weather station uses git as its version control software, and how we can develop features in parallel, and collaborate on projects. Collaborators use git to make changes to their code, make branches to develop their own features, and merge back into other branches to add their features.

The primary gain we use is the fact we can develop in parallel, all of us can be working on our own features without stepping on each others toes.

(And **when** it breaks, it's easy to go back)

## OnShape:

![onshape logo](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/onshape.PNG)

**What it is:** [OnShape](https://cad.onshape.com) is a cloud-based [MCAD](https://en.wikipedia.org/wiki/Computer-aided_design) software we use for all our mechanical design. If you are not familiar with MCAD (Mechanical Computer-Aided Design), it is software that is used for making a plan on how you are going to put mechanical parts together, as well as creating those mechanical parts from the ground-up. MCAD programs use [parametric and direct modeling](https://www.autodesk.com/products/fusion-360/blog/parametric-modeling-fusion-360-overview/) to create solids, that you can then use [additive or subtractive](https://blogs.autodesk.com/advanced-manufacturing/2018/07/29/additive-vs-subtractive-manufacturing-whats-the-difference/) manufacturing techniques to fabricate your parts. MCAD is great if you need to design a bracket to mount something, or design something to then 3d print. 

OnShape in particular was friendly because of its ability to collaborate like no other software, along with its availability. Unlike other software, OnShape is pretty much free for our purposes, and is free for everyone (as long as your documents are public), provided you are using the basic features of the software. 

Ok, yes, the burning question in the room: Why are we not using other software that is closer to industry standard? Yes, [Fusion360](https://www.autodesk.com/products/fusion-360/overview?term=1-YEAR&tab=subscription), [SolidWorks](https://www.solidworks.com), [Inventor](https://www.autodesk.com/products/inventor/overview?term=1-YEAR&tab=subscription), [Creo](https://www.ptc.com/en/products/creo/), etc. are far more industry-standard than what OnShape is, but because of the portability and accessibility of OnShape to non-mechanical-engineers, it was chosen. Furthermore, it is ***Free*** for anyone that wants to collaborate on it. And, this project was supposed to focus on electrical engineering topics, and not the complexities of mechanical design. 

With that said, I know for a fact that Fusion360 has a educational and [hobby](https://www.autodesk.com/products/fusion-360/personal) license available for free, so if it is your kind of thing, go check that out. It is definitely worth learning Fusion360, or other softwares that where mentioned here, it is genuinely useful knowledge.

> A bit of an aside, but if you are interesting in an Autodesk AutoCAD alternative, check out [QCAD](https://www.qcad.org/en/), it's my personal favorite low-cost 2d design software. 

**How BU Weather Station Uses it:** The BU Weather station uses OnShape as its primary MCAD tool for designing the rain sensor, custom mounts, and modelling the whole enclosure, electronics, and the rest of the mechanical system to make sure everything fits. It has been an invaluable tool for designing the different mechanical parts we have needed throughout the semester.

The CAD is available publicly [here](https://cad.onshape.com/documents/38c15368c41f2224b0adceca/w/e0d05cb6b75a73d47582f798/e/3b5444fd38487075b7c6d656?renderMode=0&uiState=66b572199c4ab131f3073ad0). You can make a copy and edit it, or request access from the owner.

Note that the actual mechanical assembly will differ from this CAD document. This is more for rough reference and practice than anything. 

## Visual Studio Code:

![vscode logo](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/vs-code.png)

**What it is:** [VsCode](https://code.visualstudio.com) is a text editor, primarily used by software developers to edit the text files that contain computer code. Seriously, this is just a glorified NotePad. However, we call text editors with these kinds of integration an "[IDE](https://en.wikipedia.org/wiki/Integrated_development_environment)." VsCode is an integral tool in most developers workflow anymore, and is one of the most popular text editors out there at the moment. VsCode is useful because of its advanced text editing features, extensions, and integrations with other technologies that make the lives of us developers pretty easy while editing source files. 

We chose VsCode as our text editor because it is accessible, well-tested, and versatile along the whole path of development for the weather station. This is the editor we used for the embedded firmware, writing the server applications, and for the API. VsCode has support for it all through its extensions feature. It was far easier to use one tool to do most of the jobs, rather than a bunch of different IDEs for all the different sectors of this project.

**How BU Weather Station Uses it:** We use VsCode to edit all of the code for the BU Weather Station project, as well as running some of those softwares locally.

> NOTE: VsCode actually has a git client built in, and you can get an extension called "GitLens" to make that integration even better. (GitLens may be paid now, it's been a while since I have used it)

## Nginx:

![nginx logo](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/nginx.png)

**What it is:** [Nginx](https://nginx.org/en/) is a [server](https://en.wikipedia.org/wiki/Server_(computing)) that can be used as a [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy), [HTTP](https://en.wikipedia.org/wiki/Web_server) server, [mail server](https://www.cloudflare.com/learning/email-security/what-is-a-mail-server/), and a general TCP/UDP gateway. It is not immediately obvious what this software is doing, but I will try to explain. 

> NOTE: The term "server" is typically used interchangably to reference the software on a computer that actually processes the network requests, and the computer that is doing the work itself. For the sake of this section, "service" will mean the software, and "server" will mean the actual hardware. 

Nginx's job is to handle incoming request from other [client](https://en.wikipedia.org/wiki/Client_(computing)) computers. That is the very high-level explanation. Have you ever visited [www.google.com?](https://www.google.com) You probably have. When your computer reaches out and asks another computer for the files to display google to you, a piece of software (like Nginx) has to give your computer (or "serve") those files. This is Nginx's purpose. 

Not only can it serve files from somewhere on the server it is running on to another server, but it can also re-direct your connection to another service, typically running on another [port](https://en.wikipedia.org/wiki/Port_(computer_networking)) on the same server as Nginx, or another server entirely. You can think of a port as another door your network traffic can knock on, but it is on the same preverbal apartment building that is the server (ther are tens of thousands of ports, [HTTP traffic is on port 80, HTTPS traffic](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers) (what something like google would use) is on port 443, and is used to transfer the HTML for websites).

This is how the BU Weather Station is using the software, and this is called a "reverse-proxy."

[Why not just expose the services to the internet, through their respective ports?](https://www.slingacademy.com/article/why-use-nginx-web-application-serving/) Short answer, it is easier. The long answer involves security considerations, separation of concerns, logging, load balancing (not that we'd need it), and how you would resolve which request should go to what service/server, based on what port it came in on and what it wants, yadda yadda. Regardless if exposing our services directly is a viable option, this is good practice for what is done in industry (loosely).

**How BU Weather Station Uses it:** The BU Weather station uses Nginx as a reverse-proxy for routing traffic either to the client front-end server to view the data, or the API running on a different port, which serves the raw data from the database. Basically, Nginx is the network traffic chauffer of this project. 

## Redis:

![redis logo](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/redis.png)

**What it is:** [Redis](https://redis.io) is a [database](https://en.wikipedia.org/wiki/Database). If you have ever wrote a single line of code, you know that storing data is an integral part of writing any software application. However, data can get so big that you cannot just store hundreds, or thousands of data records in a list in the [stack](https://en.wikipedia.org/wiki/Stack-based_memory_allocation), in code somewhere. Databases are also used so that multiple applications can access the same data without conflicting. 

So why not use just a file? Well, databases are able to juggle different requests, and process them without causing I/O errors with two processes trying to access the same persistent memory. Also, files do not offer a standardized form of data storage format, where as a database does. 

Redis is a little special. It's a non-relational database, where the data is stored in-memory. It's based on storing images through [key-value](https://en.wikipedia.org/wiki/Name–value_pair) pairs, and stores all of it in [memory](https://en.wikipedia.org/wiki/Computer_memory), rather than [persistent storage](https://en.wikipedia.org/wiki/Persistent_memory). Redis can also provide a [cache](https://en.wikipedia.org/wiki/Cache_(computing)), or data broker.

I mentioned redis is non-relational. This means that the key-value pairs are not structurally linked to each other through a hierarchy. Because it is non-relational, redis is also a [no-sql](https://en.wikipedia.org/wiki/NoSQL) database. SQL is a language used to perform data querys from lots of popular *relational* databases, like MySql, Sqlite, or PostgreSQL.

**How BU Weather Station Uses it:** The BU Weather station project uses Redis as its database for storing environmental data received from hardware. The hardware transmits this data over a radio, which is received by the broker, which is then transmitted, over a network to the server running redis, where the data is then stored as key-value pairs. 

This data is then queried by a different service, the API, which makes the data available to other applications that want to consume it. Either way, redis is where all the different values (temperature, humidity, pressure, isRaining, etc) are stored. 


## KiCad:

![kicad logo](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/kicad.png)

**What it is:** [KiCad](https://www.kicad.org) is an [ECAD](https://en.wikipedia.org/wiki/Electronic_design_automation) tool, (Electronic Computer-Aided Design) primarily used for designing circuit boards, and doing a limited amount of [simulation](https://www.kicad.org/discover/spice/). ECAD tools are perfect for when you want to upgrade from a [breadboard](https://en.wikipedia.org/wiki/Breadboard), or [perf board](https://en.wikipedia.org/wiki/Perfboard) to a [PCB (Printed Circuit Board)](https://en.wikipedia.org/wiki/Printed_circuit_board). Most ECAD tools (KiCad included) are split up into a schematic editor, and then a board editor. You use the [schematic editor](https://docs.kicad.org/8.0/en/eeschema/eeschema.html) for designing your circuit, and then the [board editor](https://docs.kicad.org/8.0/ca/pcbnew/pcbnew.html) for designing the actual board itself. 

KiCad is also great for documentation, with its schematic editor. You can draw out electrical schematics with various symbols and export them to a PDF.

> NOTE: KiCad has a really nice [third-party theme](https://draculatheme.com/kicad) from the folks that do all the Dracula themes.

**How BU Weather Station Uses it:** In the future, the weather station will have an actual custom board, with all the electronics on-board and the connections in copper and fiberglass. 

For now, we primarily use it for documentation, all of the circuits that are documented are drawn using KiCad.

## VirtualBox:

![virtualbox logo](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/virtualbox.png)

**What it is:** [Oracle VM Virtualbox](https://www.virtualbox.org) is [virtualization software](https://en.wikipedia.org/wiki/Virtualization), used to run [virtual machines](https://en.wikipedia.org/wiki/Virtual_machine) on a host machine, which are used for testing software, networking, or just generally when you need another OS to test something. It works by orchestrating the hardware on your machine to run a guest virtual operating system that thinks it has its own hardware, without ever knowing that theres another OS on the same machine. It's useful if you want to test software that runs on another operating system, run a [Linux](https://en.wikipedia.org/wiki/Linux)-based server on your Windows machine, or want to play around with a different OS without uninstalling your current OS.

**How BU Weather Station Uses it:** The BU Weather station uses virtualbox to run services in a testing environment, and verifying that the POSIX C/C++ software works without needing a physical Linux-based server. During demos, this is how it's recommended that you run the software. In production, it's nice to have a dedicated server (could be virtualized too).

## Ubuntu Server

![ubuntu logo](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/ubuntu.png)

**What it is:** [Ubuntu](https://ubuntu.com/download) is a company that makes a couple of very opular [Linux-Based operating systems](https://en.wikipedia.org/wiki/Linux): [Ubuntu-Server](https://ubuntu.com/server), and [Ubuntu-Desktop](https://ubuntu.com/desktop). Ubntu server is an operating system that can run on lots of different hardware, which comes with no desktop, and only a terminal for interaction. It's super "light," and can run on low-power hardware. 

Why would you want something like that? Well, it allows you to use less resources to run simple [web servers](https://en.wikipedia.org/wiki/Web_server). Imagine having a huge gaming PC, booted with the latest Windows 11, just to run services that need less than 500Mb of RAM, and impart nearly no CPU utilization. Its better to have a low-power server that runs a very light OS that then in turn, runs your services. 

This is an over-the-top example, but you get the idea. No need to have an OS that takes far more resources than the services it runs. 

**How BU Weather Station Uses it:** The BU Weather station uses Ubuntu Server as the operating system on its dedicated server, virtual, or physical. And is what will continue to be officially supported in the instructions and everything else for this software suite.

## C/C++ W/ PlatformIO:

![platformio logo](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/platformio.png)

**What it is:** For this project, we needed a way to quickly prototype and develop [firmware](https://en.wikipedia.org/wiki/Firmware) for the [ESP32 Microcontroller](https://en.wikipedia.org/wiki/ESP32). In order to accommodate those that have never written firmware before, we are using the [Arduino framework](https://www.arduino.cc/reference/en/), as its easier for beginners to enter under. Now, the Arduino framework is a poor choice for a production-deployed system like this, that would require far more control to be secure and efficient, but we, as the dev team, traded the control and quality of a micro-specific framework like [esp-idf](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/index.html), and went to Arduino to make the project more accessible. 

Now, we are using the [PlatformIO IDE extension](https://platformio.org), integrated with VSCode. This is slightly better than the [Arduino IDE](https://www.arduino.cc/en/software) because there is better support for integrating [third party libraries](https://docs.platformio.org/en/latest/librarymanager/index.html), and is far more suited for multi-file compilation. Also, the PlatformIO extension allows users to use the tools and customizations they already have in VSCode.

**How BU Weather Station Uses it:** The BU Weather station project uses the PlatformIO IDE to write all of the firmware for the BU Weather Station within VSCode.

## POSIX-Compliant C/C++ Server/Serial Applications:

**What it is:** [POSIX](https://en.wikipedia.org/wiki/POSIX) is a set of standards, set by IEEE for standard interactions for operating systems. Most of the popular Linux-based (all?) OSs implement this standard. Among other things, POSIX defines [user-space](https://en.wikipedia.org/wiki/User_space_and_kernel_space) [APIs](https://en.wikipedia.org/wiki/API) for us to use for networking, [serial](https://en.wikipedia.org/wiki/Serial_port), file manipulation, and other things. Specifically for us, we care about the serial stuff. This is very important for the broker, which communicates with the [radio](https://reyax.com/products/rylr896/) over a serial port. 

From POSIX, we use `termios` from the C standard lib, I'll let the [`man` page](https://www.man7.org/linux/man-pages/man3/termios.3.html) describe it better than I could:

> NOTE: The "man" page is kind of the [source of truth](https://www.man7.org/linux/man-pages/man1/man.1.html) for information on a command or operating system topic. If you want to know something, you use the command `man` in the terminal to look it up.

```
DESCRIPTION
       The termios functions describe a general terminal interface that
       is provided to control asynchronous communications ports.
```

> See [this](https://www.msweet.org/serial/serial.html) resource for a POSIX serial port programming guide

The termios header contains functions that are used to interact with hardware serial ports. 

Beyond the fact that this software runs on systems that are POSIX compliant (typically linux servers), they are otherwise just applications written using the C and C++ languages.

**How BU Weather Station Uses it:** The BU Weather station uses the user-space APIs provided by POSIX to interact with hardware serial ports that allow us to communicate with the radio.

## JavaScript W/ Next.js:

![nextjs logo](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/nextjs.png)

**What it is:** [Next.js](https://nextjs.org/docs) is a [React](https://react.dev) framework for building full [stack](https://en.wikipedia.org/wiki/Solution_stack#Full-stack_developer) web applications. Next.js also bundles tools for compiling, building, and deploying your web application. Everything developed with Next.js is written in [Typescript](https://www.typescriptlang.org)/[Javascript](https://en.wikipedia.org/wiki/JavaScript). For our project, we chose Typescript.

React is a Javascript framework that uses the [DOM tree](https://en.wikipedia.org/wiki/Document_Object_Model) to dynamically build the UI, Next.js puts a big wrapper around React which provides a lot more tools for developing web applications all the way from the data to the UI layer. 

Next.js is useful when you want to get a web application off the ground quickly that can have portable UI components, as well as data fetching

**How BU Weather Station Uses it:** The BU Weather Station project uses Next.js as a full-stack framework for writing the web client for visualizing data from the [redis](redis.io) database. 

## JavaScript W/ Node.js:

![nodejs logo](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/nodejs.png)

**What it is:** [Node.js](https://nodejs.org/en) is a [runtime environment](https://en.wikipedia.org/wiki/Runtime_system) so that we can run javascript outside of the browser. Lots of APIs use Node.js with [express.js](https://en.wikipedia.org/wiki/Express.js) on the back-end to access databases and return the data through [HTTP requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods) as [JSON](https://en.wikipedia.org/wiki/JSON). 

express.js is another form of server software, kind of like Next.js. Although, express.js is mostly useful for designing [web API](https://en.wikipedia.org/wiki/Web_API) that return data somehow, without a user interface.

If you read the [redis](https://redis.io) section, you know that we have a bunch of data stored in a redis database on a server somewhere. A good way of accessing that data is making an [HTTP GET](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/GET) request that returns redis data as JSON to a client.

**How BU Weather Station Uses it:** The BU Weather Station's API is written in Javascript using Node.js with the express.js framework. The API returns data as JSON to the client.

## ESP32 Microcontroller

![esp32 micro](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/esp32.png)

**What it is:** The [ESP32 Microcontroller](https://en.wikipedia.org/wiki/ESP32) is essentially a super-small, use-case-specific computer that has small memory, and a weak processor that does one thing, over and over again. [Microcontrollers](https://en.wikipedia.org/wiki/Microcontroller) in general are use-case specific devices complete with a CPU, Memory, and [Peripherals](https://electronicguidebook.com/what-are-microcontroller-peripherals/) which are used for interfacing with lower-level [ICs](https://en.wikipedia.org/wiki/Integrated_circuit), typically through [serial communication](https://en.wikipedia.org/wiki/Serial_communication). 

> A good example of a common microcontroller is the Arduino family of Unos, Megas, and Nanos.

The ESP32 microcontroller does all of this, but also has WiFi and bluetooth capabilities, which are useful for connecting [IoT](https://en.wikipedia.org/wiki/Internet_of_things) projects. This particular controller is also well-supported, and relatively cheap. 

So, why a microcontroller? Well, we don't need a whole lot of computing power, and microcontrollers also have exposed pins called [GPIOs](https://en.wikipedia.org/wiki/General-purpose_input/output) (General Purpose In-Outs) which we can use for interacting with other Integrated Circuits. (Through digital, analog, or serial interfacing)

**How BU Weather Station Uses it:** The BU Weather station uses its microcontroller on the weather station hardware for measuring the temperature, pressure, and humidity through the [BME280](https://www.bosch-sensortec.com/products/environmental-sensors/humidity-sensors-bme280/) sensor through serial via the [I2C protocol](https://en.wikipedia.org/wiki/I²C). 

The controller also measures the voltage supplied by the light-level circuit with the [photo-resistor](https://en.wikipedia.org/wiki/Photoresistor). Also, the controller turns a status LED on and off, and writes commands to the radio to send data. 

---

# Required Knowledge

Ideally, none. This document aims to give you the knowledge base you need to understand this project, or at least, give you the tools needed to seek the information out yourself. However, the weather station project covers **alot** of bases.. and here are some:

- Version control w/ git (see git software above)
- Computer Networking
- Basic Circuits
- Radio Communication
- Microcontrollers
- Embedded Software (C/C++ w/ Arduino Core)
- Server-Side Software (C/C++) - POSIX
- APIs (Javascript)
- Web
- Databases (redis)

The following section should try it's best to introduce you to these topics, and describe how they are being used throughout the BU Weather Station project, as well as give you tools and links to learn more about each topic on your own.

## Version Control W/ git

The BU Weather station uses the [git](https://git-scm.com) version control software to manage all the files in this codebase. For an introduction to git, and a bit on version control, read the section on git above. 

Some more, external resources for learning about git:
- [git docs](https://git-scm.com/docs)
- [w3schools](https://www.w3schools.com/git/default.asp)
- [git-guides](https://github.com/git-guides)

## Networking

The BU Weather station system uses multiple services, running on either one or more servers (depending on your setup). To those that have little or no experience in computer networking, how all of these different services communicate can be confusing. I will try to build all the relevant topics from the ground up. 

**IP Addresses**

First off, all computers that have IP (Internet Protocol) compatible hardware will have an [IP address](https://en.wikipedia.org/wiki/IP_address) that uniquely identifies that computer on a particular network. A good metaphor for this would be your house number, while the network you are on is your street. 

IP addresses define both a network and a host address. For instance, your computer could be assigned the IP: `192.168.16.21`, with the network mask `255.255.255.0`. This means that your computer is on the network defined by: `192.168.16` with host address `21` on that network. (You can deduce which part is network and which is host form the network mask). In another example, if I have the IP address `10.0.0.102` and the network mask `255.0.0.0`, then your computer is on the network defined by: `10` with host address `0.0.102` on that network.

This is similar to our mail metaphor. Your street can be the "network" part of the address, and your house number the "host" part of the address. Your mail man needs both to deliver mail to the correct house. Notice that: some computer networks need more "subnets" (streets) than "hosts" (houses), and other networks need more "hosts" (houses) than "subnets" (streets).

> The important take-away from this is that every computer on a network has an IP address, and that IP address describes both a subnet, and a host address, which is how the "mail" (packets) of the internet are transferred in and across networks.

![ipv4 address](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/ipv4-address-bytes.png)

> [image link](https://docs.digitalocean.com/screenshots/vpc/vpc-ip-anatomy.6b178b63cc72849678ddaddc133b6acf233c87b67a938a20a057a2601beaa91c.png)

**Servers**

Furthermore, I would like to explain what a "[server](https://en.wikipedia.org/wiki/Server_(computing))" is. A server is a computer, connected to the internet, that gives back information (or "serves" it) to other computers on a reachable network which are requesting that information. For instance, your web browser may ask Google's servers for the text files to draw www.google.com. The google computers then "serve" your computer with that information. 

Next, I would like to point out: I am going to use the word **server(s)** to describe the physical computer that is running software, and **service(s)** as the software that is responsible for processing incoming network requests, running on those server(s). But note that the word "server" is typically used inter-changeably to describe both the physical computer, and software that is processing network requests.

Servers and your computer both have IP addresses. Your computer, if it knows a server's address, can send network packets too it. That is pretty much that! The BU Weather station uses servers for this purpose, to send data to and from various computers that all share a network, or are otherwise reachable on that network. Later in this document, we will go into more specific detail on what services are doing what, and what data is available publicly by clients, and what is internal. 

![servers working](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/servers-transfering.gif)
> [image credit](https://giffiles.alphacoders.com/276/2767.gif)

> Note there are some more advanced things going on to ensure that the Bradley University network can connect to the BU Weather Station server, but that will all be documented somewhere when the time is appropriate, and for those that have the knowledge/experience to use it.

## Basic Circuits

The BU Weather station does not have any complicated electrical circuits present on the system, most of the hard work is done by [IC](https://en.wikipedia.org/wiki/Integrated_circuit)s we are interfacing with, or by the [microcontroller](https://en.wikipedia.org/wiki/Microcontroller) itself with its on board [ADCs](https://en.wikipedia.org/wiki/Analog-to-digital_converter). However, it is still important to grasp the basics of things like voltage, current, [Ohms law](https://en.wikipedia.org/wiki/Ohm%27s_law), and whatnot to make sure that you do not harm any equipment, or short ICs out.

It is expected, as electrical engineering students, that you are familiar with this stuff. (If you are not a EE student maintaining this project, maybe expand this section)

## Radio Communication

The BU Weather station needs a way to communicate with a broker, that can forward the data to the [database](https://en.wikipedia.org/wiki/Database) and services that need it. This is where the [radio communication](https://en.wikipedia.org/wiki/Radio) comes in. There is a whole wiki page explaining why we did not use WiFi or bluetooth, linked [here](https://github.com/ImtiazAtBradley/VIP_Weather/wiki/ESP32-Rf-Range)

**Antennas**

Understanding the basics of how an [antenna](https://en.wikipedia.org/wiki/Antenna_(radio)) works is paramount to understanding radio communication. Now, [RF engineering](https://en.wikipedia.org/wiki/Radio-frequency_engineering) (Radio Frequency Engineering) is a whole beast in and of itself, and I am going to do my best so summarize and simplify a very, **very** complex field:

Antennas are nothing more than a wire that is designed to resonate at a certain frequency (and a small range around it), kind of like a tuning fork. Just instead of pressure waves, the antenna "wiggles" the electrons around it, creating a propagating electro-magnetic field (seen below). Note that for our antenna, we are running at 915MHz, which is part of the [ISM](https://en.wikipedia.org/wiki/ISM_radio_band) (Industrial Scientific and Medical) band, as allocated by the [FCC](https://en.wikipedia.org/wiki/Federal_Communications_Commission)

![dipole antenna](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/dipole-antenna.gif)

![antenna field](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/antenna-field.gif)

> [image credits](https://en.wikipedia.org/wiki/Antenna_(radio))

Antennas convert alternating electric current to [electro-magnetic](https://en.wikipedia.org/wiki/Electromagnetic_radiation) waves, and vice-versa, allowing us to receive signals from them. Eventually, the antenna signal is converted to/from a [digital signal](https://en.wikipedia.org/wiki/Digital_signal) (either *on* or *off*) that software then works with. Luckily for us, we do not need to familiarize ourselves with the details of "how" the antenna actually turns on, off, or what frequency it is transmitting at. 

All we care about is we have data, and we want to send it over the antenna. This is where choosing a physical layer matters, as well as the supporting circuitry to run it. This leads us into the next section.

**Physical Layer/LoRa**

A "[Physical layer](https://en.wikipedia.org/wiki/Physical_layer)" is the term the cool kids use to describe the logic which determines *how* information is transferred over a physical medium. This is similar to language, we all define how we talk to each other and agree upon it, so everyone that speaks English can understand each other. For our 915Mhz radio, we'll pick the [LoRa](https://en.wikipedia.org/wiki/LoRa) proprietary physical layer, developed by [Semtech](https://www.semtech.com/lora/) to transfer our data over an antenna. 

You can think about it this way: We want to send the text: "HELLO" over our radio. This translates to: `01001000 01000101 01001100 01001100 01001111` in ASCII encoding. With a LoRa module like the [RFM95](https://www.sparkfun.com/products/18085), we just send that string of bits, and it handles all the transmitting and receiving for us. 

In laymen's terms, we say: "Hey, LoRa, we need you to send `01001000 01000101 01001100 01001100 01001111`." and LoRa says: "Well ok, I'll do that." We do not have to worry about how that data is transferred at all, or how the antenna actually behaves.

**Data Transmission**

LoRa transmits data over the antenna through a process called CSS ([Chirp Spread Spectrum](https://en.wikipedia.org/wiki/Chirp_spread_spectrum)) where 1's and 0's are represented by "up-chirps" and "down-chirps" in frequency. 

![chirps galore](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/css.png)

> [image credit](https://raw.githubusercontent.com/ttulka/blog-assets/master/lora-spreading-factor-explained/lora-chirps.png)

LoRa uses a combination of these chirps in a cool way to transmit our binary data over the air to a receiver.

**Important Pointers:**

- Try to make sure your antennas are oriented the same way, if one is vertical, make the other one vertical
- Be mindful of how much power you are using, and how long you are transmitting. You are operating on open airspace, and should be considerate of others.
- Review the FCC rules regarding the ISM band

## Microcontrollers

![uno r3](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/unor3.jpg)

[Microcontrollers](https://en.wikipedia.org/wiki/Microcontroller) are an integral part of many projects that require some level of computer processing, or interfacing with external [IC](https://en.wikipedia.org/wiki/Integrated_circuit)s. 

If you are not familiar, microcontrollers are a sort of dumbed-down computer on a single integrated circuit, and have more pins available for interfacing with ICs, built-in CPU, memory, and storage, and lots of different [peripherals](https://en.wikipedia.org/wiki/Peripheral) for performing common hardware tasks. Microcontrollers are fantastic at doing one small thing, over and over again, typically running very close to hardware, and don't have the type of computing power your laptop or home PC would have, and are *very* low-cost.

Some examples of microcontrollers you might be familiar with already are: the [Arduino Uno R3](https://docs.arduino.cc/hardware/uno-rev3/), the [ESP32](https://en.wikipedia.org/wiki/ESP32) family (used in this project), the [STM32](https://en.wikipedia.org/wiki/STM32), etc. These are all microcontrollers that are common in the hobbyist space for building things. 

**Peripherals/GPIO**

Peripherals & [GPIO](https://en.wikipedia.org/wiki/General-purpose_input/output) are by far, the most important part of a microcontroller, and what set them apart from [microprocessors](https://en.wikipedia.org/wiki/Microprocessor), which are purely used for processing data (microprocessors also usually don't have memory and storage built in). 

Some common peripherals include:

- Timers -> Is quite literally, a timer. Except it works on far smaller scales than your average egg timer on the kitchen stove
- [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation) -> Pulse-Width-Modulation, for generating variable duty-cycle square waves
- [ADCs](https://en.wikipedia.org/wiki/Analog-to-digital_converter) -> for reading voltages and representing them as numbers in memory
- [Serial communication](https://en.wikipedia.org/wiki/Serial_communication) -> I2C, SPI, CAN, etc. for communication between the microcontroller and other Integrated Circuits

GPIO is the: General Purpose In/Out, and is used to read/write digital signals (on/off). You can imagine how useful this is. GPIO pins perform actions like turning a relay on/off, or switching an LED on/off.

You can see some of these in the block diagram below of an ESP32-S2 microcontroller with WiFi and Bluetooth capabilities

<img src="https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/esp32block.jpg" width="600">

>[image credit](https://www.electronics-lab.com/wp-content/uploads/2020/03/ESP32-block-diagram.jpg)

**When are Microcontrollers Appropriate**

Microcontrollers work best in environments that need to perform a task that doesn't involve a whole lot of computing power, and typically entails interfacing with hardware through one of the microcontroller's available peripherals. They also work best for designs where a PC or SBC ([single board computer](https://en.wikipedia.org/wiki/Single-board_computer)) with a microprocessor would be more than over-kill for processing power, and you need more I/O. Microcontrollers are also very low-cost, making them easily accessible in cheap products, where a more powerful computer could cost far more. 

It may be best to give some examples for when a microcontroller, or other option is more appropriate:

- Running a website that you designed yourself, where users can access it -> **PC/SBC**
- Turning an LED on/off through WiFi -> **Microcontroller**
- Communicating with a temperature sensor and showing those results on a LCD screen -> **Microcontroller**
- Running a database and API to fetch environment data from -> **PC/SBC**
- Writing a serial-interface that connects to a radio, which posts data to an IP network that contains a database -> **PC/SBC**
- Bridging connection from a PC to a low-level device, like a motor driver through GPIO -> **Microcontroller**

## Embedded Software

"*Embedded Software*" refers to the executable programs that runs on the various hardware systems we run, that is specific to that hardware.

Typically, [embedded software](https://en.wikipedia.org/wiki/Embedded_software) runs in a resource-constrained (low memory, low power, low processing power) environments, and may not run on top of an [operating system](https://en.wikipedia.org/wiki/Operating_system) (we call this "bare metal"). When embedded software does run on top of an operating system, it is typically a [real-time operating system](https://en.wikipedia.org/wiki/Real-time_operating_system) like [FreeRTOS](https://en.wikipedia.org/wiki/FreeRTOS) or [Zephyr](https://en.wikipedia.org/wiki/Zephyr_(operating_system)). Also, you may see embedded software targeting a fully-fledged OS like a [linux](https://en.wikipedia.org/wiki/Linux)-based OSs. Embedded targets typically have limited user-interface options. You will not typically see a [GUI](https://en.wikipedia.org/wiki/Graphical_user_interface) attached to lower-level embedded software (like a program that controls a motor depending on if a button is pressed) like you would see with desktop software that you interact with.

> The ESP32 uses FreeRTOS under the hood by default.

Usually, we use C/C++ programming languages to write embedded software, but this depends on the tool set the manufacturer of the target you are writing for gives you. For instance, Arduino UNO development boards that are sporting the [ATMega](https://en.wikipedia.org/wiki/ATmega328) microcontrollers typically use the Arduino Framework to write embedded software, and do not run with a RTOS. However, you are free to bypass this and use [Microchip Studio from Microchip](https://www.microchip.com/en-us/tools-resources/develop/microchip-studio) (the manufacturer of these microcontrollers) to use their tool set for writing software.

This is a pretty big topic to cover, and I hope this is a good overview. The main take-aways are this:

- When writing embedded software, it is usually for a low-resource environment.
- Typically, you'll be interacting with hardware directly
- You most likely will not have an operating system available to you
- You will probably be targeting a microcontroller.
- Typically C/C++

> Yes, embedded firmware targets a lot more than microcontrollers, but for the entry-level learner that will find use in this information, it is probably a micro

## Server-Side Software

"*Server-Side*" software is a bit of a category I am making up myself. This is because it is not quite application software, but it is certainly not embedded software. So, with that being said, "Server-Side" software typically runs on a [server](https://en.wikipedia.org/wiki/Server_(computing)), meant to respond to network requests (surprising, right?).

Unlike embedded software, server-side software (in my opinion) is typically written for higher-order computers that are running a full-featured operating system (windows, MacOS, linux, etc). The operating systems server software runs on typically gives the software the tools to do it's job, like network access and a file system.

Think about it this way: In embedded software, you're given a live chicken, and are asked to bake a cake. Writing server software targeting an OS on a higher order computer is like having access to a grocery store for the same task. More access to tools, but the trade-off is less hardware control, and more resources needed to run software that may have the same function. 

> I'm using the term "server" here in this section to reference both the hardware, and the software. 

> Yes, embedded systems are perfectly capable of hosting "servers," however I think that it is important to talk about what back-end software might look like on a micro, and what it might look like on higher-order computers, and the distinctions between the two. 

**Purpose**

Typically, server software is designed to respond to incoming network requests from [clients](https://en.wikipedia.org/wiki/Client_(computing)). This could be all the way from a simple script that sends a pre-defined packet upon request to a port, to a fully-fledged [REST api](https://restfulapi.net) or web app that clients have a continuous connection to.

Regardless of the complexity, the purpose is the same: serve data to other computers, and process information coming from others. 

For example, the BU weather station includes a couple pieces of server software for providing a web client, and an [API](https://en.wikipedia.org/wiki/API). Both of which have the primary job of fetching local data, and talking to clients through the network. 

**Languages**

You have many more choices in languages when it comes to Server-side software, because of the presence of the operating system. As long as you have not written your own flavor of unixy OS, you are probably working in an environment that run-times support: like Node.js and Python. This gives you access to higher-level languages.

Typically, servers that need to be very fast are written in C/C++ for performance reasons. While other servers that do not need to be that quick, can use a higher-level language, like Python or Javascript. 

The choice of "which language" is also up to the requirements of the server itself. For instance, the weather station has an API server, written in Javascript because it does not handle that many requests and does not need to be very fast. The weather station also sports a broker, that is kind of like a server in the way it runs in the background in the OS [user-space](https://en.wikipedia.org/wiki/User_space_and_kernel_space), just without external access and is written in C/C++.

**Take-aways**

Overall, just understand the differences between embedded, server, and application software (generally):

| Embedded | Server | Application |
| --- | --- | --- |
| Low Resource Requirements | Medium Resource Requirements | Medium/High Resource Requirements |
| No/Limited OS | Runs on OS | Runs on OS |
| Limited Direct User Interaction | Typically no Direct User Interaction | Direct user interaction | 
| Limited GUI for Users | Rarely a GUI for Users | Usually has a GUI |
| C/C++, Assembly typical languages | Most high and low level languages | Most high and low level languages |

## APIs

[API](https://en.wikipedia.org/wiki/User_space_and_kernel_space) stands for (Application Programming Interface) and can mean a couple of different things. Long story short: APIs expose a way for your code to retrieve information from other code, or perform some action outside of your current code-base. Examples of this could be: reading content from a file, or accessing the network interface to send data.

For instance, the <fcntl.h> header for C, which contains functions for file operations. For instance, you can open a file using the function `open()`. We would consider the publicly-exposed functions for us to use the "API." Because it gives our **Application** a **Interface** that we can use to **Program** the behavior of our software.

Now, when we say "an API" sometimes, we are referring to a *very* specific [type of API](https://en.wikipedia.org/wiki/Web_API), a web-hosted server that will respond to request for data or actions in some standardized format.

To give you a kind of distinction for these two, I'll give some examples:

If I were to say something like "use the [POSIX](https://en.wikipedia.org/wiki/POSIX) networking APIs to write this" I mean using the API exposed by a library for network programming

If I were to say: "Make a call to the [National Weather Service API](https://www.weather.gov/documentation/services-web-api) for data" I mean an API in the web sense.

I think this distinction is important, because it can be confusing the first time you learn the term "API."

**In Web Development**

An API in web development is typically referencing a RESTful API that you can retrieve data from, or set data to. For instance, if you make a HTTP GET request to the JSON test api https://jsonplaceholder.typicode.com/posts/1 you get the data:

```JSON
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
  "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
}
```

This is what some people may refer to as just an "API" generically.

**Take-Aways:**

- Generally, an API is an interface that exposes code so your code can interact with it
- Sometimes, the term "API" is generically referencing a web-hosted RESTful API that returns data

This distinction is important because the BU Weather Station works with both.

## Databases

[Databases](https://en.wikipedia.org/wiki/Database) are exactly what they sound like, they are programs that help manage storing data, and requesting that data. The "redis" section above does a good job of giving an overview of why databases are important. I'll expand on that knowledge here, so read that section first.

Databases come in two main groups: **[relational](https://en.wikipedia.org/wiki/Relational_database)** and **[non-relational](https://en.wikipedia.org/wiki/NoSQL)**.

**Relational Databases** are databases that store data in structured tables, that can link to one-another depending on the data the rows in those tables contain. Relational databases typically have strict formats for their data that is defined right off the bat. A good example would be an application that needs a database to store users and their online orders. Each user row in the users table will have a list of orders that will *relate* to other rows in the "orders" table. You can see how structured data can be useful

**Non-Relational** databases store data in a format where the data you enter does not relate to other data records that are saved to that database. If the records you save are related to each other, it is not nearly as intimately as relational databases. Essentially, non-relational databases are a goose on the loose free-for-all to store data however and wherever you want. This is useful for projects where you do not necessarily care about how the data is stored, just that it *is* stored, and you can access it.

Non-Relational databases are useful for storing data that does not relate to each other

**How They Run**

Typically, you have to install the database software, and then start the service on your machine, which you can then access using one of the methods described below.

For instance, a Redis install includes a server that you must run in order to access the database.

**How you access them**

*CLI clients*

Most databases come with a [CLI](https://en.wikipedia.org/wiki/Command-line_interface) client that you can use through your OSs terminal to manipulate the databases (format the data, add data, request data). You will typically use the CLI for things like administration and testing, but is not how you would typically access the data from your code.

*APIs/Clients*

Pretty much all databases that you will use will come with several options for different programming language clients. These clients is how you access the data contained in your database. These "clients" are just libraries that were written by the people that wrote the databases that give you the ability to access them from your code.

# Instruction n stuff here

## Parts List

## Required Mechanical Tools

## Required Software Tools

Split this and the previous 2 sections into: 

- weather station
- broker
- web server

## Mechanical Assembly Instruction & Considerations

## Electrical Schematics

## Software Bring-Up

# Technical Overview

The following sections of this document are meant to go into detail about the various parts of the BU Weather Station project and how they work. I'll start off with a quick block diagram, and work into some design decisions, as well as some detailed documentation on the software portions of this project.

## Block Diagram/Overview

The "BU Weather Station" project is comprised of a few distinct sets of hardware and software. First off, the weather station is split up hardware-wise into the weather station hardware, and the server hardware. The weather station hardware runs the firmware, while the server-side hardware hosts the broker, database, API, and front-end web server.  

> The term "front-end" I'm using here describes the portion of the software that handles direct user interaction: Users navigating to the webserver, and being served with a graphical interface that displays the data (in the form of the website)

You can see how this is all split up in this block diagram:

![Block Diagram](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/weather-station-block.png)

The firmware communicates with a LoRa radio that operates on the 915MHz band, which transmits frames from the weather station to the broker which is hosted on the server software (that is somehow attached to another radio through a serial connection)

Users can then request data from the API, running on the server. The server will return data formatted as JSON.

TODO: INSERT SAMPLE HERE

Then, users can access a user interface from a web server running on the server hardware. Users navigate to the server on the network, and can go to the website to be presented with this interface: 

![Weather Station Website](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/weather-station-website.png)

## Why LoRa (915Mhz) Radio? 

So, what is LoRa, and why did we choose it as the physical layer radio communication between the weather station, and the broker?

**What is LoRa?**

LoRa is a wireless, proprietary radio physical layer developed by Semtech for long range RF transmission. (Multiple miles of range in line-of-sight) LoRa is able to achieve such long range through methods like a lower receiver sensitivity, and a smart implementation of Chirp Spread Spectrum (CSS).

**Why We Chose LoRa**

Really, the only requirement for the communication between the weather station and the broker is that the communication must be wireless, and reach far enough we can put the weather station really anywhere on campus. With that being said, the first two wireless communication methods that would come to mind are Bluetooth and WiFi (which both run on 2.4GHz)

So what is wrong with just using WiFi/Bluetooth? Well... nothing, depending on the range. Remember: One of our requirements is long range communication. 

Have you ever sat in your car outside, and try to start your music? You may relate to the frustration of realizing that your phone is still connected to the WiFi, so you angrily switch to cellular data because your WiFi sucks. But you are right outside your house! This is because WiFi has relatively short range, especially because the higher frequencies (2.4GHz/5GHz depending on what type of "router" you are using) have to pass through obstacles. See this image below that gives a better idea of what happens when these signals pass through walls:

![wifi-bluetooth through walls](https://github.com/ImtiazAtBradley/VIP_Weather/blob/main/images/wifi-blu-rf-example.png)

This is a bit of a dramatization, and I am not sure what the *exact* test that resulted in this image was, but you get the idea, the signal decays rapidly in a normal sized home. However, this is why we cannot use WiFi/Bluetooth. Higher frequencies just generally don't travel as far.

### Don't Believe Me? Here's Some Math:

There is an equation that can give us the power of a signal, given a distance, after a thing called "free-space-path-loss." Google it if you are curious. Regardless, it gives us the distance the signal can travel. Now, please keep in mind that this is an *extreme* simplification, and there should be a lot more that goes into calculating the *real* maximum distance calculations. I am aiming to show the difference in range, just by frequency.

> Experts beware: Please don't eat me alive for this, it's for demonstrative purposes

This Free Space Path Loss (FSPL) is represented by the formula:

$$
\text{FSPL} = 20\log_{10}d_{km} + 20\log_{10}f_{GHz} - 92.45
$$

Where:

$f$ is frequency, in GHz

$d$ is distance, in kilometers

Rearranging the equation to solve for distance in kilometers and frequency in MHz results in:

$$
d_{km} = 10^{(\text{max path loss} - 32.44 -20\log_{10}f_{MHz})/20}
$$

Our maximum path loss is (put very very simply): 
$$
\text{Max Path Loss} = \text{Tx Power} - \text{Rx Sensitivity} + \text{Tx Gain}
$$

Let's say our max path loss is something like: $20 - (-70) = 80$ (This is a very very rough estimation)

So, let's figure out the distance for the two frequencies: LoRa's at `915Mhz` and WiFi/Bluetooth's at `2.4GHz` `(2400 MHz)`.

WiFi (2.4GHz):

$$
d_{km} = 10^{((80) - 32.44 -20\log_{10}(2400))/20} = 0.099492 \text{ km} = 99.4 \text{ m}
$$

LoRa (915MHz):

$$
d_{km} = 10^{((80) - 32.44 -20\log_{10}(915))/20} = 0.26096 \text{ km} = 260.96 \text{ m}
$$

> Note that these are not the ranges you would get. You would need to account for more losses within your max path loss equation.

As you can see, just the change in FSPL from frequency dramatically increases the distance at which we can receive data.

There are also more things that make LoRa receive at longer distances:

- Better receiving at/below the noise floor
- Better receiver sensitivity
- More resilient to interference

Further more, the protocols that are built on top of WiFi and Bluetooth end up needing more power because of connection-based ideologies which require more transmission time, and therefore: more power. LoRa is just a physical layer, so we implement it with a connection-less protocol. (less transmission time) 

> This is random, but if you're at all interested, bluetooth actually provides a lower-power solution called BLE that is *very* useful in low-power and embedded applications.

For all these reasons, we chose LoRa as our radio communication protocol.

## Why Arduino Framework & C++?

So, why did we choose to use the Arduino Framework, rather than a manufacturer SDK for developing the firmware that goes on the ESP32 microcontroller? Mainly, this comes down to the fact that this project is developed by mostly first and second year students. Working immediately with manufacturer specific SDKs, setting up tool sets, and digging through miles of documentation are not beginner-friendly tasks. I wanted this project to be beginner-friendly for those who want to work on it, so, therein lies the necessity for the Arduino Framework. 

With that being said, we are using a VSCode extension called PlatformIO, which gives a *mucH* better development experience, and allows easy loading of third-party source, whereas the Arduino IDE is notorious for being unfriendly to anyone who wants to write third-party C/C++ code to use in their project. PlatformIO also gives the user a better build process than the Arduino IDE does.

## Binary vs ASCII "Bradley-Cast" Protocol

Note that there is documentation in both the README and the wiki describing the protocol that connects the two radios, one attached to the weather station, and another to the broker (usually running on the server hardware). These are **two separate** protocols:

- The README one is the one currently in use, and is ASCII-based (Uses human-readable text)
- The wiki one is the protocol that is *proposed* but not currently in use, and uses a binary protocol with no human-readable text

The advantage of an ASCII protocol is ease-of-use, and human readability. However, ASCII protocols typically take more data to transmit the same information in comparison to a binary protocol

As I said, binary protocols typically take less units of data to transmit the same information as a text-based protocol. Binary protocols can also be "easier" to parse. I'll explain below:

For instance, what if we want to transmit the number `1345.67`? 

- A text-based protocol would encode this number as: "1345.67" (0x31 0x33 0x34 0x35 0x2E 0x36 as raw data)
- A binary-based protocol would encode this as a single-precision floating point number: (0x44 0xA8 0x35 0x71)

The binary-based protocol transmits the same information, but in 4 bytes rather than 6 bytes.

As for binary protocols being easier to parse:

Let's say we want to transmit the number `55341.78`:

- A text-based protocol would encode this number as: "55341.78" (0x35 0x35 0x33 0x34 0x31 0x2E 0x37 0x38) as raw data.
- A binary-based protocol would encode this as a single-precision floating point number: (0x47 0x58 0x2D 0xC8) as raw data.

Notice how the binary protocol is still 4 bytes, while the ASCII protocol encodes that number as 8 bytes which changed from the last example? This makes decoding ASCII protocols harder in some fashions than binary ones. This variability of data length typically means adding delimiters too, increasing the overhead for bandwidth for the same information.

### If Binary is Better, why are we not Using it?

It was just an ordering error. I even have a prototype library for encoding/decoding weather station messages, but the radios we bought ([RYLR896](https://reyax.com/products/rylr896/)) only support an AT command interface. As a consequence, we can only transmit data in ASCII format, therefore, we use the ASCII protocol.

**AT Commands?**

"AT Commands" is more of a telecom thing, but devices using them support a text-based protocol for interfacing. (Configuration, sending data, etc)

> Experts: Yes, I know this is a perversion of what an "AT Command" means, especially in IoT or Networking spaces, but this is good enough context for the novice reader.

# Embedded Software

In this section, I'll aim to go into detail about the BU Weather Station's embedded firmware, written in C/C++ using the Arduino Framework. 

**Expected Pinout**

| Microcontroller GPIO Pin # | Peripheral Description | Peripheral Pin |
| --- | --- | --- |

**Turning On Debugging**

You can turn on the "Debugging" mode of the firmware by uncommenting the line near the top of the file that reads: `// #define DEBUG`. This will turn all of the printing statements on, dumping debug data to the serial console. (115200 baud)

**Booting**

The Weather Station hardware starts off by attempting to initialize all of the external sensors (including the radio). This initialization is handled by this section of firmware:

```cpp
// weather_station.cpp
/**
 * @brief Initialize all sensors on the weather station
 *
 * @return true -> Successful initialization
 * @return false -> Initialization failed
 */
bool
ws_init() {

    hal_setup_digital();

    Wire.begin(21, 22, 5000);

    Serial1.begin(115200);

    // Setup radio
    reset_radio(13);
    set_address(0);

    return hal_setup_bme();
}
```

If the weather station fails to boot, it will perform an error blink cycle 3 times, then attempt to re-boot. This can be seen by this portion of the main firmware:

```cpp
while (!ws_init()) {
    // Blink a couple times to notify user
    for (int i = 0; i < 3; ++i) {
        ws_set_status_led(true);
        delay(1000);
        ws_set_status_led(false);
        delay(1000);
    }
}
```

**Looping / Main Task**

After this, the firmware reads all of the sensor data, and packs it into a data structure:

```cpp
temp_c = ws_get_temperature();
isRaining = ws_is_raining();
humidity = ws_get_humidity();
pres_kpa = ws_get_pressure();
isSunny = ws_is_sunny();

wd.temp_c = temp_c;
wd.isRaining = isRaining;
wd.humid = humidity;
wd.pres_kpa = pres_kpa;
wd.isSunny = isSunny;
```

Note that the weather station will blink once every 15 seconds to indicate the weather station is operating normally.

The weather station then checks if it is time to transmit. And if it is, it transmits the data over the RYLR896 radio:

```cpp
if (millis() - lastTransmit > TX_INTERVAL_MS) {
  String temp_c, humid, pres_kpa, isRaining, lightLevel;
  temp_c = String(wd.temp_c);
  humid = String(wd.humid);
  pres_kpa = String(wd.pres_kpa);
  isRaining = String(wd.isRaining);
  lightLevel = String(wd.isSunny);
  String d = "T" + temp_c + "|H" + humid + "|P" + pres_kpa + "|R" + isRaining + "|L" + lightLevel;

  ws_tx_data(1, d);

  ws_set_status_led(true);
  delay(15);
  ws_set_status_led(false);

  lastTransmit = millis();
}
```

And then it goes back and does the loop over again.

And that's really all of what the firmware does, I would highly recommend going through the source code to learn more about the firmware.

# Broker

The "broker" plays the role of the middle man between the BU Weather Station hardware, and the weather station server software. The broker is capable of communicating with a connected RYLR896 radio, and receiving packets from the weather station containing the environment data it has measured.

The broker is written in C++,  and is expected to be ran on a system with `hiredis` installed for redis db communication, and is POSIX compliant (`termios` for the serial communication to the radio). Instructions for installing the hiredis library are out-of-scope for this document, and should be located somewhere else in the weather station docs. 

**The main file**

The broker's main file is somewhat short and sweet. Short enough to put here:

```cpp
#include <cerrno>
#include <chrono>
#include <cstring>
#include <iostream>
#include <ratio>
#include <sys/stat.h>
#include <hiredis/hiredis.h>
#include <cstdlib>
#include "broker.h"
#include "broker_database.h"
#include "constants.h"

// ============================ MAIN PROGRAM ============================

int
main(int argc, char *argv[])
{
   if (argv[1] == nullptr)
   {
      std::cout << "INVALID INPUT. SEE USAGE:\n\n";
      Broker::help();
      exit(EXIT_FAILURE);
   }

   BrokerDatabase brokerDb(bc_broker::redis::ip, bc_broker::redis::port, 3);

   if (argc == 3 && strcmp(argv[1], "reset-ws") == 0)
   {
      int id;

      try
      {
         int id = std::stoi(argv[2]);
      }
      catch (const std::invalid_argument &e)
      {
         std::cout << "Invalid ID. See Usage";
         Broker::help();
         exit(EXIT_FAILURE);
      }

      brokerDb.resetDbForStation(id);

      exit(EXIT_SUCCESS);
   }

   // Run broker scheduler every 20ms
   Broker broker = Broker(brokerDb, std::chrono::duration<int, std::milli>(100), argv[1]);

   // Print program header
   Broker::printProgramHeader();

   // SETUP SERIAL FILE

   if (!broker.serialFileGood() || !broker.setupSerialPort())
   {
      std::cerr << "INVALID FILE INPUT. SEE USAGE:\n\n";
      Broker::help();
      exit(EXIT_FAILURE);
   }

   std::cout << "[DEBUG] Initialized serial port\n";

   // HACK: Write to radio to set it up
   broker.writeToPort("AT+ADDRESS=1\r\n");

   // TRY TO CONNECT TO REDIS SERVER

   if (!broker.dbGood())
   {
      std::cerr << "Connection to redis DB failed\n";
      std::cerr << "hiredis Error: " << broker.getDbError() << "\n";
      exit(EXIT_FAILURE);
   }
   std::cout << "[INFO] Successfully connected to database\n";

   while (1)
   {
      broker.runScheduler();
   }
}
```

This file's responsibilities are:

- Receive and validate command line arguments
- Schedule the broker to run every 20ms
- Check and set up the serial port
- Set up the radio
- Handle errors along the way

Most of the functionality for the broker itself is located in its respective `broker.cpp` and `broker.h` source files. In total, there are three classes that make up the broker program:

- `Broker` -> The heart of the program, implements all of the functionality needed to perform the actions of a weather station broker
- `MessageParse` -> Is capable of taking raw string data that is received from the weather station and turning it into structured data.
- `BrokerDatabase` -> Which is a class that contains the interface from the broker to the redis database that the broker posts data too.

The `Broker` depends on the two other classes that I mentioned. Kind of like this: 

> Note that: in UML class diagrams, the arrow of dependency goes *toward* the class that is depended upon

```mermaid
classDiagram
    Broker ..> MessageParse
    Broker ..> BrokerDatabase
```

There are also a couple of header files defining classes for structured data:

- `WeatherData` (in WeatherData.h) -> Stores weather data
- `MessageResponse` (in MessageResponse.h) -> Stores a response from the radio

Again, the `MessageResponse` class depends on the `WeatherData` class:

```mermaid
classDiagram
    MessageResponse ..> WeatherData
```

The full chart looks a little something like this:

```mermaid
classDiagram
  Broker ..> MessageParse
  Broker ..> BrokerDatabase
  MessageParse ..> MessageResponse
  MessageResponse ..> WeatherData
```

**Constants**

The file `Constants.h` contains editable constants, like versioning information.

**Terminal Configuration**

I think that it's important to point out this function that sets up the terminal:
```cpp
bool
Broker::setupSerialPort()
{
   int file, rc;
   struct termios options;

   file = open(m_filePath.c_str(), O_RDWR | O_NOCTTY | O_NDELAY);
   if (file < 0)
   {
      return false;
   }
   m_fd = file;

   // Set baud rate to 115200
   cfsetispeed(&options, B115200);
   cfsetospeed(&options, B115200);

   // Input settings
   options.c_iflag &= ~(IGNBRK | BRKINT | PARMRK | ISTRIP | INLCR | IXON | IXOFF | IXANY);
   options.c_oflag &= ~OPOST;
   options.c_lflag &= ~(ECHO | ECHONL | ICANON | ISIG | IEXTEN);
   options.c_cflag &= ~(CSIZE | PARENB);
   options.c_cflag |= (CS8 | CLOCAL | CREAD);

   options.c_cc[VMIN] = 0;
   options.c_cc[VTIME] = 0;

   rc = tcsetattr(file, TCSANOW, &options);

   if (rc == 0)
   {
      // Flush the current buffer of data
      // See: https://stackoverflow.com/questions/13013387/clearing-the-serial-ports-buffer
      sleep(2);
      tcflush(m_fd, TCIOFLUSH);
      m_serialUp = true;
      return true;
   }
   else
   {
      return false;
   }
}
```

This is a great starting point for setting up a serial port on a device implementing a `termios` interface in "raw" mode. This took me a hot minute to get right, and I hope this helps someone out in the future. 

For those that don't know what's going on: this funtion is setting up a big data structure with a bunch of bit flags that is going to configure how the serial port connected to the radio behaves. It is us telling the system how we want to 'talk' to the radio. For more information, this is a phenominal resource I found:

- [Serial Programming Guide for POSIX Operating Systems](https://www.msweet.org/serial/serial.html)
- [PDF Version](https://www.ing.iac.es/~docs/external/serial/serial.pdf)

Also: **PLEASE CONSULT YOUR SYSTEMS BUILT-IN `man` PAGE** for termios. [here](https://www.man7.org/linux/man-pages/man3/termios.3.html) is a web version for reference. 

**Further Information**

I would recommend looking through the source code if you have more questions. As of writing this, there are not a whole lot of comments, but there are plenty of debugging statements for you to use. 

# API

The API is a Node.js server running on an exposed server so that people can access the data from the weather station. Without the API, the data would just be stuck on some server somewhere, impossible to access by anyone outside of the administrator(s) of the server. 

The API gives anyone with access to the weather station server over the network the ability to query data from the server in the JSON format. 

**Node.js?** See the section explaining this technology above, but in short, Node.js is a javascript runtime commonly used for writing APIs and back-end servers. We are also using a package called *express.js* which provides all of the HTTP server functionality needed to actually allow other computers to make connections to the Node.js program. 

Put simply, your computer makes a HTTP GET request to the API, running on a server over an IP network. The server responds with a file containing JSON data. A little something like this:

```mermaid
sequenceDiagram
  Your Computer ->> IP Network: HTTP GET to 192.168.16.32
  Note right of IP Network: Assuming that 192.168.16.32 is the Server's IP
  IP Network ->> IP Network: Find the server in network
  IP Network ->> Weather Station Server: Route HTTP GET to BU Weather Station Server
  Weather Station Server ->> Weather Station Server: Fetch data from Redis DB
  Weather Station Server ->> IP Network: Respond with JSON data
  IP Network ->> Your Computer: Route Response with JSON back to computer
```

The source code is short enough to put here:

```js
const Redis = require("ioredis")
const express = require("express")

const redis = new Redis({
	port: 6379,
	host: "localhost",
	retryStrategy(times){
		const delay = Math.min(times * 50, 2000)
		return delay
	},
})
const app = express()
const port = 27500

redis.on('error', function (e) {
	console.log(`REDIS CLIENT ERROR: ${e}`)
})

async function getWeatherData(){
	// TODO: Eventually, we may want to get data from stations with different IDs
	const items = await redis.xrevrange("weather-station:0", "+", "-", "COUNT", 100)

	let obj = {
		weatherData: []
	}

	for (var i = 0; i < items.length; i++){
		obj.weatherData[i] = {
			timestamp: items[i][0],
			temp_c: items[i][1][1],
			humid_prcnt: items[i][1][3],
			pressure_kpa: items[i][1][5],
			is_raining: items[i][1][7],
			light_level: items[i][1][9],
		}
	}

	return obj
}

app.get('/api/envdata', async (req, res) => {
	let data = await getWeatherData()

	res.json(data)
})

app.listen(port, () => {
	console.log(`Bradley Weather Station API listening on port ${port}`)
})
```

The above code does something a little like this: 
```mermaid
flowchart TD
    a([Start]) --> b[Include redis and express packages]
    b --> c[Print to log that the API is running]
    c --> d[Wait for request...]
```

When a HTTP GET request is received:

```mermaid
flowchart TD
    a([Message Received]) --> b[Get data from redis database]
    b --> c[Return data to user in JSON]
```

(This flowchart correlates quite heavily to the Weather Station's responsibility in the sequence diagram above)

The API returns data in this sort of format:

```
TODO: PUT JSON HERE
```

**Useful Docs**

- [Node.js Docs Page](https://nodejs.org/docs/latest/api/)
- [Express.js Home Page](https://expressjs.com)

# Web Client

The web client is a website that was written by our group to demonstrate the capabilities of the weather station. It was written in Typescript using the Next.js framework for website design. There should be instructions for running this website elsewhere in the documentation. 

This is the web client currently accessible to those on the Bradley University network, and how most students will be interracting with this project.

Because this web client was just an example for *what* an end-user could do, I'll leave it up to you to do the research into the source code and Next.js documentation to fully understand what is going on there. 

Here is a screenshot of the website:

![BU Weather Station Example Website](./weather-station-website.png)

Note the graphs' x unit is technically in "Previous Samples" so the bigger the number, the higher the number of samples ago that data was logged.

**Useful Documentation:**

- [Next.js Learn](https://nextjs.org/learn)
- [Next.js Documentation](https://nextjs.org/docs)
- [Chart.js Homepage](https://www.chartjs.org)

# User Manual

TODO: COMPLETE USER MANUAL

---
>***Last  revision:** Jacob Simeone (jsimeone0105@gmail.com), 2024-08-20*