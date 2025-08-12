# How to create module in Golang 
Project is called as module in Golang. To create module in Go, we can use ``go mod`` command, but we have to create a new folder first.

## Create Golang Module Step-by-Step
1. Create a new folder

   ```
    mkdir your-folder-name && cd your-folder-name
   ```

2. Create a module

   ```
    go mod init your-module-name
   ```
   The module name should be same with your folder name, it's optional, but most of Golang Developer will use same name for folder name & module name.

## Run Golang Code
1. Build Golang code to binary file

   ```
    go build
   ```
   ``go build`` will find a main function in your entire module then runs it automatically.
   The main package should has one main function. If you have multiple main function, Golang will thrown an error that tells you have multiple main function. It happens because Golang doesn't allow you to have multiple function with the same name in the same module.

2. Run single Golang code

   ```
    go run your-golang-file.go
   ```
   This command can be used if you're in development mode or when you're learning Golang when you want to run a single Golang file.


## go.mod file
We can see our module name and golang version

## Noted

Golang is case-sensitive as like as another programming language suchs as Python, Java, or PHP, but semicolon is optional like Javascript.