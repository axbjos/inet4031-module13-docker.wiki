# INET4031 Module 13 Lab 13

In this technical activity we are going to continue to explore Linux Containers and Docker.

Containers are another foundational technology in modern IT.  Nearly website you visit will be managed using containers.

A mentioned in the Module 12 lecture slides, a container is a form of virtualization - Operating System virtualization.

Machine virtualization requires us to completely virtualize every aspect of a computer. Containers are Operating System virtualization, but we don't need to virtualize the whole OS. Just the parts we need and only the parts we need to an Application.

A web application consists of the following:

- Hardware: virtual or physical
- Operating System: manages the hardware, implements fundamental services like networking, disk storage
- Platform Dependencies: if we want to run a web app, we need a web server like Apache, we'll need a programming language like PHP
- Application Code: the application itself.  Like the PHP Crude CRUD app

A container does the following:

- implements "just enough" of an OS, only that which will be needed by the dependencies and the application. This virtualized "just enough" OS is the BASE of our container
- Bundle application dependencies with the "just enough" OS container
- Bundle application code with the "just enough" OS container

An application and its dependencies can now be moved as a unit...as a....container to any server capable of running containers.  The only thing that needs to be installed on the server is a container management system.  For example there is no need to install Apache on the target server.  The server only needs to be running Docker or some other container management system.  All we need to do is deploy the container because the application's dependencies have been bundled together in the container.