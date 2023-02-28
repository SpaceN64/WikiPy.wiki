# How to Install:
## Step 1:

Copy & Paste the code underneath into your terminal:

`pip install wikipedia`

Then, copy the underneath path (for your OS), and open the file in either notepad or a IDE or your choice):

**Windows:**

`/home/your username/.local/lib/python3.4/site-packages/bs4/init.py`

**macOS:**

`/Library/Frameworks/Python.framework/Versions/3.10/lib/python3.10/site-packages/wikipedia.py`

Go to _line 389_, and replace the line of code with `lis = BeautifulSoup(html, "html.parser").find_all('li')`.

## Step 2:

Make sure you have wikipedia, time, os, and sys installed on your computer. Time, os, and sys are automatically
added to your computer as modules once you download python. Wikipedia however, is not automatically added
to your computer.

If you need to install wikipedia onto your computer, go to step 1.

## Step 3:

Set your interpreter as `3.10.2 64-Bit`.

> Why is this step important?

This is crucial, as the wikipedia module will not work if it is set to a higher or lower version number.

## Step 4:

And you're done! You can now run the python script and it will work!

