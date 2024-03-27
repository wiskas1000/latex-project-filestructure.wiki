Welcome to the wiki!

This repository aims to deliver an easy way to start a LaTeX project. 

# Main objectives
The current focus is to provide a simple setup with easy deployment on a system.
* File structure template for a LaTeX project
* Easy deployment of the file structure
* Basic build and version control setup

Note that it is **not** the intention of the project to provide document styling [read: the styling of the output document (pdf)]. 

## Deliverables
Overall, the deliverables for the project should include
1. Must: A file structure template 
2. Must: A way for deployment of this file structure
3. Should: A way for build-setup
4. Could: A way for version control setup

For the first releases, the scope will be severely limited. 
Broadening of scope will happen as the project progresses.
The very first iteration will focus on a project with a report-like deliverable. 
1. File structure template for a LaTeX project _like a report_.
2. A way for deployment of this file structure _to a Linux-based system_.
3. A way for automating build-setup _using a Makefile or latexmk_.
Compiling will focus on _pdflatex_.
4. A way for automating a Git-setup for each LaTeX project. 

## Background
Over the years, the project owner used LaTeX to create hundreds of documents.
The start of creating the LaTeX sourcefiles almost always consisted of copying an entire folder, copying parts of previously used TeX-code or writing a similar structure from scratch. The aforementioned steps deliver inconsistent code and document structures. 
This project came to life with the sole intention to ease the setup for future LaTeX projects by automating the boring parts.

### Document types
In the past, the project owner used LaTeX to create different type of documents:
+ Presentations
+ Reports
+ Letters
+ Homework
+ Curriculum Vitae
+ Lab results
+ Books
+ Teaching materials
+ Teaching material solutions
+ School tests
+ School test solutions with reponse models 
+ Articles

The project owner understands that document-types can have a different sourcecode-complexity and might also need a different project structure and deployment structure. This could be tackled in a later stage by broadening the scope. While developing the project files, the issue of scope-broadening needs to be considered.

# Project organisation
The main project organisation (release schedule, development) is described on [Project organisation](https://github.com/wiskas1000/latex-project-filestructure/wiki/Project-organisation).

## Development team
Help is always welcome! See [project organisation](https://github.com/wiskas1000/latex-project-filestructure/wiki/Project-organisation#how-to-help) for information on development.
