# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT

Remove the directory "my-folder"

<img width="602" height="347" alt="image" src="https://github.com/user-attachments/assets/5db511a2-c9cd-40ac-9988-a064698d3a9f" />


## COMMAND AND OUTPUT


Create the file Rose.txt

<img width="525" height="105" alt="image" src="https://github.com/user-attachments/assets/703dedbc-0a53-4df5-88aa-6f15a18a028a" />


## COMMAND AND OUTPUT


Create the file hello.txt using echo and redirection

<img width="532" height="126" alt="image" src="https://github.com/user-attachments/assets/75a1b893-e2a4-4e00-a484-140288c63724" />


## COMMAND AND OUTPUT

<img width="430" height="218" alt="image" src="https://github.com/user-attachments/assets/bf11eb38-25d3-45fd-a45e-67302eb06c93" />


## COMMAND AND OUTPUT

Remove the file hello1.txt

<img width="456" height="212" alt="image" src="https://github.com/user-attachments/assets/6f5f8c2f-ca27-4500-a532-1a8f2fadf9ce" />


## COMMAND AND OUTPUT

List out the file hello1.txt in the current directory

<img width="447" height="395" alt="image" src="https://github.com/user-attachments/assets/662f0d21-aefc-4b0b-a4d8-d7950a35d345" />


## COMMAND AND OUTPUT

List out all the associated file extensions 

<img width="767" height="290" alt="image" src="https://github.com/user-attachments/assets/bd7dd11b-5403-49ef-a7ce-4b70de4c4fa1" />


## COMMAND AND OUTPUT

<img width="587" height="197" alt="image" src="https://github.com/user-attachments/assets/202c783f-1dc5-4a9e-9356-2328e83c705f" />



Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".
```
@echo off
set name=John
echo Hello, %name%!
pause
```




## OUTPUT
<img width="456" height="80" alt="image" src="https://github.com/user-attachments/assets/e9443201-844c-45d7-a318-784ae0b163db" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.

```
@echo off
:main
set /p number=Enter a number:
set /a remainder=%number% %% 2

if %remainder%==1 (
    echo %number% is an odd number.
) else (
    echo %number% is not an odd number.
)

:choice
set /p continue=Do you want to check another number? (Y/N):
if /i "%continue%"=="Y" goto main
if /i "%continue%"=="N" goto end
echo Invalid choice, please enter Y or N.
goto choice

:end
echo Thank you for using the odd number checker!
pause
```


## OUTPUT

<img width="657" height="232" alt="image" src="https://github.com/user-attachments/assets/94aa8a9e-bd73-4590-a66b-1fb7fa3599b9" />




Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.
```
@echo off
for %%i in (1 2 3 4 5) do (
    echo Number: %%i
)
pause
```



## OUTPUT

<img width="477" height="182" alt="image" src="https://github.com/user-attachments/assets/8606a309-01b1-40f7-b697-577dfa3a3ca2" />





Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):
```
@echo off
if exist sample.txt (
    echo sample.txt exists.
) else (
    echo sample.txt does not exist.
)
pause
```

## OUTPUT

<img width="588" height="232" alt="image" src="https://github.com/user-attachments/assets/262a5534-8b83-4408-bbdf-93d1f14f1f3f" />



Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.
```
@echo off
:menu
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit

set /p choice=Choose an option:

if "%choice%"=="1" goto hello
if "%choice%"=="2" goto createfile
if "%choice%"=="3" goto end
goto menu

:hello
echo Hello, World!
goto menu

:createfile
echo Creating a file...
echo This is a new file > newfile.txt
goto menu

:end
echo Goodbye!
pause
```

## OUTPUT

<img width="551" height="432" alt="image" src="https://github.com/user-attachments/assets/5fe67001-9f3a-42be-9443-7cf387fdba6b" />




# RESULT:
The commands/batch files are executed successfully.

