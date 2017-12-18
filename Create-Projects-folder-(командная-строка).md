c:\>mkdir Projects - создаем папку для всех проектов на компе
c:\>cd Projects - переходим в папку
c:\>Projects>mkdir Test - создаем папку для проекта
c:\>Projects>cd Test
c:\>Projects\Test>virtualenv venv - создаем виртуальное окружение для проекта
c:\>Projects\Test>venv\Script\activate - активируем виртуальное окружение
<venv>c:\>Projects\Test>cd venv
<venv>c:\>Projects\Test\venv>pip install Django==1.11 - ставим Django в виртуальное окружение
<venv>c:\>Projects\Test\venv>cd ..
<venv>c:\>Projects\Test>mkdir project - создаем папку на одном уровне с виртуальным окружением (ВО) и будем ее использовать для хранения кода, файлов requirements.txt, .gitignore и .git, а также для пуша на github
<venv>c:\>Projects\Test>cd project
<venv>c:\>Projects\Test\project>django-admin startproject helloworld - создаем папку на одном уровне с .git, которую переименуем в тотале в src 
<venv>c:\>Projects\Test\project>git init - инициализируем локальный репозиторий
<venv>c:\>Projects\Test\project>git remote add origin https://...... - привязываем .git к глобальному репозиторию
<venv>c:\>Projects\Test\project>pip freeze > requirements.txt - создаем конфигурационный файл с информацией о ВО
<venv>c:\>Projects\Test\project>git add .
<venv>c:\>Projects\Test\project>git commit -m "комментарий к загрузке"
<venv>c:\>Projects\Test\project>git push -u origin master (для первого пуша, потом просто push)
<venv>c:\>Projects\Test\project>git commit -m "комментарий к загрузке"
<venv>c:\>Projects\Test\project>cd src
<venv>c:\>Projects\Test\project\src>python manage.py runserver (смотрим в браузере)
ctrl + c
<venv>c:\>Projects\Test\project\src>python manage.py migrate
<venv>c:\>Projects\Test\project\src>python manage.py createsuperuser
name
email
pwd
confirm pwd
