### 1. How to run the automated tests using "pytest"?

a. Install the "pytest" library using : 

#### _pip install pytest_

b. configure the test cases with correct test data (file_id and file_name)

c. For running the test cases present in "tests" directory :

To run all the test cases present inside "tests" directory

#### _python -m pytest tests/_

To run the test suite named "test_file_downloads.py" inside "tests" directory:

#### _python -m pytest tests/test_file_downloads.py_

### 2. Test scenarios that could not be automated in time:

a. File download of size more than 1 GB

b. Internet connection lost during large size file download

c. Running the script from linux client

d. Trying to download using unauthorized users
   

