1. Clone the repo <br>
```
git clone https://github.com/Siphesihle1/ai_shopping_system
cd ai_shopping_system
```

2. Create and activate a python environment (you need to have python and virtualenv installed): <br>

Linux:
```
virtualenv venv
source venv/bin/activate
```

Windows:
```
virtualenv venv
.\venv\Scripts\activate
```

3. Add the the following lines to <code>./.git/info/exclude</code> or <code>.\\.git\info\exclude</code> <br>

Windows:
```
.\venv\
.\django_project\__pycache__\
.\ecommerce\__pycache__\
.\ecommerce\migrations\__pycache__\
```

Linux:
```
./venv/
./django_project/__pycache__/
./ecommerce/__pycache__/
./ecommerce/migrations/__pycache__/
```

4. Install all the required dependencies <br>
```
pip install -r requirements.txt
```

5. Go to settings.py and change the database connection and host details
   - Change DATABASES["HOST"] from 'localhost' to '148.100.76.106'
   - Change ALLOWED_HOSTS[0] from '148.100.76.106' to 'localhost'

6. Run <code>python manage.py runserver localhost:PORT</code>
