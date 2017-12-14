c:\>Project\Test>mkdir project
c:\>Project\Test>cd project
c:\>Project\Test\project>git clone https://github.com/teslascience/Test.git . (проект клонируется в папку project. "." в конце указывает на то, что клонируется содержимое Test)
c:\>Project\Test\project>cd..
c:\>Project\Test>virtualenv venv
c:\>Project\Test>venv\Scripts\activate
<venv>c:\>Project\Test>cd venv
<venv>c:\>Project\Test\venv>
<venv>c:\>Project\Test>cd project
<venv>c:\>Project\Test\project>pip install -r c:\>Project\Test\project\requirements.txt
<venv>c:\>Project\Test\project>cd src
<venv>c:\>Project\Test\project\src>python manage.py runserver
