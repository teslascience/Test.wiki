c:\>Project\Test>mkdir project
c:\>Project\Test>cd project
c:\>Project\Test\project>git clone https://github.com/teslascience/Test.git . (проект клонируется в папку project. "." в конце указывает на то, что клонируется содержимое Test)
c:\>Project\Test\project>cd..
c:\>Project\Test>virtualenv venv (создаем произвольное ВО на компе)
c:\>Project\Test>venv\Scripts\activate (активируем ВО)
<venv>c:\>Project\Test>cd venv 
<venv>c:\>Project\Test\venv>pip install -r c:\>Project\Test\project\requirements.txt (устанавливаем автоматически в ВО все пакеты прописанные в requirements)
<venv>c:\>Project\Test\project>cd src
<venv>c:\>Project\Test\project\src>python manage.py runserver (смотрим в браузере проект)
