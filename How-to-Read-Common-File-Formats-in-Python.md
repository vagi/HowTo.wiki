## Table of Contents

* Extracting from Zip files in Python
* Reading Text files in Python
* Import CSV file in Python using Pandas
* Reading Excel file in Python
* Importing Data from Database using Python
* Working with JSON files in Python
* Reading data from Pickle files in Python
* Web Scraping with Python
* Reading Image files using PIL
* Read multiple files using Glob


## Extracting from Zip Files

Zip files are a gift from the coding gods. It is like they have fallen from heaven to save our storage space and time. Old school programmers and computer users will certainly relate to how we used to copy gigantic installation files in Zip format!

But technically speaking, ZIP is an archive file format that supports lossless data compression. This means you don’t have to worry about your data being lost in the compression-decompression process (Silicon Valley, anyone?).

Here, let’s look at how you can open a ZIP folder with Python. For this, you will need the zip file library in Python.






## Importing Data from a Database using Python

When you are working on a real-world project, you would need to connect your program to a database to retrieve data. There is no way around it (that’s why learning SQL is an important part of your data science journey).

Data in databases is stored in the form of tables and these systems are known as Relational database management systems (**RDBMS**). However, connecting to RDBMS and retrieving the data from it can prove to be quite a challenging task. Here’s the good news – we can easily do this using Python’s built-in modules!

One of the most popular RDBMS is SQLite. It has many plus points:

* Lightweight database and hence it is easy to use in embedded software
* 35% faster reading and writing compared to the File System
* No intermediary server required. Reading and writing are done directly from the database files on the disk
* Cross-platform database file format. This means a file written on one machine can be copied to and used on a different machine with a different architecture
* There are many more reasons for its popularity. But for now, let’s connect with an SQLite database and retrieve our data!

You will need to import the **sqlite3** module to use SQLite. Then, you need to work through the following steps to access your data:

* Create a connection with the database **connect**(). You need to pass the name of your database to access it. It returns a Connection object
* Once you have done that, you need to create a cursor object using the **cursor**() function. This will allow you to implement SQL commands with which you can manipulate your data
* You can execute the commands in SQL by calling the **execute**() function on the cursor object. Since we are retrieving data from the database, we will use the SELECT statement and store the query in an object
* Store the data from the object into a dataframe by either calling **fetchone**(), for one row, or **fecthall**(), for all the rows, function on the object

And just like that, you have retrieved the data from the database into a Pandas dataframe!

A good practice is to save/commit your transactions using the **commit**() function even if you are only reading the data.

You can read more about SQLite in Python from the official [documentation](https://docs.python.org/2/library/sqlite3.html).


## Working with JSON Files in Python

**JSON (JavaScript Object Notation)** files are lightweight and human-readable to store and exchange data. It is easy for machines to parse and generate these files and are based on the JavaScript programming language.

JSON files store data within {} similar to how a dictionary stores it in Python. But their major benefit is that they are language-independent, meaning they can be used with any programming language – be it Python, C or even Java!

Python provides a **json** module to read JSON files. You can read JSON files just like simple text files. However, the read function, in this case, is replaced by **json.load**() function that returns a JSON dictionary.

Once you have done that, you can easily convert it into a Pandas dataframe using the **pandas.DataFrame**() function: see the code.


## Reading Data from Pickle Files in Python

Pickle files are used to store the serialized form of Python objects. This means objects like list, set, tuple, dict, etc. are converted to a character stream before being stored on the disk. This allows you to continue working with the objects later on. These are particularly useful when you have trained your machine learning model and want to save them to make predictions later on.

So, if you serialized the files before saving them, you need to de-serialize them before you use them in your Python programs. This is done using the **pickle.load**() function in the pickle module. But when you open the pickle file with Python’s **open**() function, you need to provide the ‘**rb**’ parameter to read the binary file.


## Web Scraping using Python

Web Scraping refers to extracting large amounts of data from the web. This is important for a data scientist who has to analyze large amounts of data.

Python provides a very handy module called requests to retrieve data from any website. The requests.get() function takes in a URL as its parameter and returns the HTML response as its output. The way it works is summarized in the following steps:

1. It packages the Get request to retrieve data from webpage
2. Sends the request to the server
3. Receives the HTML response and stores in a response object

The tree-like structure of the HTML content retrieved by our request is not very comprehensible. To improve this readability, Python has another wonderful library called BeautifulSoup.

BeautifulSoup is a Python library for parsing the tree-like structure of HTML and extracting data from the HTML document.

Find more about BeautifulSoup in this [here](https://www.analyticsvidhya.com/blog/2019/10/web-scraping-hands-on-introduction-python/?utm_source=blog&utm_medium=how-to-read-common-file-formats-python).

Right, let’s see the wonder of BeautifulSoup.

To make it work, we need to pass the text response from the request object to **BeautifulSoup()** which creates its own object – “soup” in this case. Calling **prettify()** on BeautifulSoup object parses the tree-like structure of the HTML document.


### The webpage has a lot of **pictures** of the famous monuments in Odesa and other things related to Odesa. 

Let’s try and store these in a local folder.

We will need the Python urllib library to retrieve the URL of the images that we want to store. 
It has a **urllib.request()** function that is used for opening and reading URLs. Calling the **urlretrieve()** 
function on this object allows us to download objects denoted by the URL to a local file:
`see code`

The images are stored in the “img” tag in HTML. These can be found by calling find_all() on the soup object. After this, we can iterate over the image and get its source by calling the get() function on the image object. The rest is handled by our download function:

`see code`


## Reading Image Files using PIL

The advent of Convolutional Neural Networks (CNN) has opened the flood gates to working in the computer vision domain and solving problems like object detection, object classification, generating new images and what not!

But before you jump on to working with these problems, you need to know how to open your images in Python. Let’s see how we can do that by retrieving images from the webpage that we stored in our local folder.

You will need the Python PIL ([Python Image Library](https://pillow.readthedocs.io/en/stable/)) for this job.

Simply call the open() function in the Image module of PIL and pass in the path to your image:
<see code>

## Read Multiple Files using Glob

And now, what if you want to read multiple files in one go? That’s quite a common challenge in data science projects.

Python’s **Glob** module lets you traverse through multiple files in the same location. Using **glob.glob()**, we can import all the files from our local folder that match a special pattern.

These filename patterns can be made using different wildcards like  “*” (for matching multiple characters), “?” (for matching any single character), or ‘[0-9]’ (for matching any number). Let’s see **glob** in action below.

When importing multiple .py files from the same directory as your Python script, we can use the “*” wildcard:
<see code>