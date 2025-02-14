# Introduction

This is how to add custom ratings into JS Engine.

**This only supports 1.36.0+**

# Tutorial

To add additional Rating Sets, follow these steps:

Inside YourMod/images, create a new folder called `ratings`.

![image](https://github.com/user-attachments/assets/33609d2f-65c2-473c-a9e2-d72a1d46cad7)

Inside the ratings folder, create a new Text Document called list. It can also be called list.txt if you have the File Extensions setting turned on in your File Explorer!

![image](https://github.com/user-attachments/assets/a0c055e9-a812-4407-b438-7270db47acfe)

Now inside the text file, add the name of your Rating Sprite folder into it.

![image](https://github.com/user-attachments/assets/adbf5228-f42e-4e9e-917b-8bc83c8893ff)

Then in the same folder, create a new file with the same name as that option (put it in all lowercases, and any spaces will be replaced with "-"!)

![image](https://github.com/user-attachments/assets/5a20eb82-3b5b-4b1d-84ba-6cba830dc0ab)

Now inside it, put your rating sprites in there (including numbers) and the folder should look like this:

![image](https://github.com/user-attachments/assets/28d86429-4e60-4f3a-a6fe-c2e597eb84d8)

After that, open JS Engine, and if you performed all the steps correctly (and are running 1.36.0 or later), the option should show in the menu!

![image](https://github.com/user-attachments/assets/406c557d-ffa7-4057-b753-45d690340988)

..and also work ingame!

![image](https://github.com/user-attachments/assets/0ad38a68-e3bf-4533-8a1d-f3c07afe7278)


## Optional things

You can also add 3 additional files for further customization:

hitStrings

![image](https://github.com/user-attachments/assets/61433391-9c3e-44a2-9f6a-361aa2d164cf)

fcStrings

![image](https://github.com/user-attachments/assets/b421d67b-2ddb-4ad3-a543-0380cab98afa)

judgeCountStrings

![image](https://github.com/user-attachments/assets/e2e49869-692c-4f2b-88e9-754607b09a88)

If you add these, it's important to know that you'll need this amount of lines for each file for them to work properly:

- fcStrings: 10 lines
- hitStrings: 6 lines
- judgeCountStrings: 6 lines

Each line corresponds to the string that will be used by the game.