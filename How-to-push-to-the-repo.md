1. Go to settings.py and change the database connection and host details
   - Change DATABASES["HOST"] from '148.100.76.106' to 'localhost'
   - Change ALLOWED_HOSTS[0] from 'localhost' to '148.100.76.106'

2. Stage your changes <br>
```
git add *
```

3. Commit your changes <br>
```
git commit -m <comment>
# <comment> should describe the changes you made
# e.g Removed line 5 in <file>
```

4. Push your changes to the repository <br>
```
git push origin master
```