c:\>mkdir Projects - создаем папку для всех проектов на компе
c:\>cd Projects - переходим в папку
c:\>Projects>mkdir Test - создаем папку для проекта
c:\>Projects>cd Test
c:\>Projects\Test>virtualenv venv - создаем виртуальное окружение для проекта
c:\>Projects\Test>venv\Script\activate - активируем виртуальное окружение
<venv>c:\>Projects\Test>cd venv
<venv>c:\>Projects\Test\venv>pip install Django - ставим Django в виртуальное окружение
<venv>c:\>Projects\Test\venv>cd ..
<venv>c:\>Projects\Test>mkdir project - создаем папку на одном уровне с виртуальным окружением (ВО), которую переименуем в тотале в src и будем ее использовать для хранения кода, файлов requirements.txt, .gitignore и .git, а также для пуша на github

