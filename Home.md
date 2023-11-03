Welcome to the Cody_Stride-soen341projectF2023 wiki!

# Installation Guide

This guide will walk you through the steps to install and set up the project on your local machine.

## Prerequisites

1. Before you begin, make you have the following installed:

- Git: [Download and install Git](https://git-scm.com)
- Node.js: [Download and install Node.js](https://nodejs.org)

2. After installing Node.js, install the prefered package manager (yarn):

```
npm install -g yarn
```

3. Once the installation is complete, you can verify it by checking the Yarn version:
```
yarn --version
```

## Clone the repository
1. Open your terminal or command prompt.
2. Navigate to the directory where you want to clone the project.
3. Run the following command to clone the repository:

```
gh repo clone AdamYoshi/Cody_Stride-soen341projectF2023
```

## Installing Pocketbase

Pocketbase is an open source backend that has an embedded database (SQLite),
and it is one of the easiest backends to work with.

1. [Download](https://pocketbase.io/docs) the correct release of Pocketbase that corresponds to your OS.
2. Extract the zip file.
3. Move the executable to the project folder.

## Install the dependencies

1. Go to the project directory:

```
cd Cody_Stride-soen341projectF2023
```

2. Install project dependencies using yarn:

```
yarn install
```

# Developing features

With the current installation, you are now ready to develop the features of the website.

1. To start the database:

```
./pocketbase serve
```

You can access the database's admin panel on your browser via the following link:
```
http://127.0.0.1:8090/_/
``` 

2. Begin developping

```
yarn dev
```
