![](http://www.iconshock.com/img_jpg/REALVISTA/development/jpg/256/rpm_package_icon.jpg)
# Spec Files

The spec file, short for specification file, defines all the actions the rpmbuild command should take to build your application, as well as all the actions necessary for the rpm command to install and remove the application. Each source RPM should have the necessary spec file for building a binary RPM.

The spec file is a text file. The normal naming convention is to name the file with the package name and a .spec filename extension. For example, the jikes package spec file would be named jikes.spec.

Inside the spec file, format the information on the package using a special syntax. This syntax defines how to build the package, version numbers, dependency information, and everything else you can query about a package. This syntax differs slightly depending on the sections in the spec file. The following sections describe these spec file sections and the necessary syntax in each section.

## Example of SPEC file:

     Name:           beta_project
     Version:        0.1.0
     Release:        2%{?dist}
     Summary:        the SPEC file
     License:        Public License
     URL:            http://github.com/yolmant
     Vendor:         Yolmant
     Source0:        beta

     %Preamble -- The preamble section contains information about the package being built and define any dependencies to 
     the 
     package. In general, the preamble consists of entries, one per line, that start with a tag followed by a colon, and 
     then some information.

     %prep -- In this section, we prepare the software for building process. Any previous builds are removed during this 
     process and the source file(.tar) file is expanded, etc.

    %setup -- which removes any previous builds, untar the source files and changes the ownership of the files. You can 
    also use sh scripts under %prep section to perform this action but %setup macro simplifies the process by using 
    predefined sh scripts.

    %description -- the description section usually contains description about the package.
    
    %description    A baby spec file that wants to grow up and be a REAL spec file.

    %build -- This is the section that is responsible for performing the build. Usually the %build section is an sh script.

    %install -- the %install section is also executed as sh script just like %prep and %build. This is the step that is 
    used for the installation.

    %files -- This section contains the list of files that are part of the package. If the files are not part of the %files 
    section then it wont be available in the package. Complete paths are required and you can set the attributes and 
    ownership of the files in this section.

    %clean -- This section instructs the RPM to clean up any files that are not part of the application’s normal build 
    area. Lets say for an example, If the application creates a temporary directory structure in /tmp/ as part of its 
    build, it will not be removed. By adding a sh script in %clean section, the directory can be removed after the build 
    process is completed.

## CHROOT

is an operation that changes the apparent root directory for the current running process and their children. A program that is run in such a modified environment cannot access files and commands outside that environmental directory tree. This modified environment is called a chroot jail.

## RPM build

![](https://scontent.fsnc1-1.fna.fbcdn.net/v/t31.0-8/18589110_10212134264967260_5258587949272743332_o.jpg?oh=55343a6ff2824c0954ddb81b61cd9606&oe=59B8F426)