Welcome to the robotframeworkCode wiki!

Create separate venv for Project to::

1) New venve will create python lib inside the project 
2) Install intelljiBot @selenium plugin for support 

when chrome driver launch for old version even if env path is set to the latest chrome driver 

-------------------
Download Chromedriver.exe from its official website and keep this .exe file in 'C:\Python27\Scripts' directory.Now mention this path as your environment variable eg. C:\Python27\Scripts\chromedriver.exe Now Restart your computer and execute your test case.

-------------

Command to install:: 

pip install robotframework
pip install selenium
pip install --upgrade robotframework

run code  :: robot -d results \Tests\Google\GoogleSearch.robot

run with env : robot -d results -v env:prod F:\Python\RobotFrameworkDemo\Tests\eBay\Adv3Search.robot
