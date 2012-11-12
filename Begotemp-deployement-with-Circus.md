For python 2.7

# Install software:
> atp-get install virtualenv  
> cd /home/myself  
> mkdir anuket  
> cd anuket  
> virtualenv env  
> source env/bin/activate  
> pip install circus chaussette  
> pip install pyramid  
> pip install anuket  
> git clone git@github.com:miniwark/begotemp.git  
> cd begotemp  
> python setup.py develop  

Begotemp may need the last development version of anuket. 
In this case change like this after 'pip install pyramid':
> git clone git@github.com:lazaret/anuket.git
> cd anuket
> python setup.py develop
> cd..
> git clone git@github.com:miniwark/begotemp.git  
> cd begotemp  
> python setup.py develop  

Normally after install here is the list of installed python modules:

Babel==0.9.6  
Beaker==1.6.4  
Chameleon==2.10  
FormEncode==1.2.4  
GeoAlchemy==0.7.1  
Mako==0.7.3  
MarkupSafe==0.15  
PasteDeploy==1.5.0  
Pygments==1.5  
SQLAlchemy==0.7.9  
WebHelpers==1.3  
WebOb==1.2.3  
alembic==0.4.0  
anuket==0.5.2  
-e git+git@github.com:miniwark/begotemp.git@1234123412341234123412341234123412341234#egg=begotemp-dev
chaussette==0.4  
circus==0.5.2  
cracklib==2.8.19  
cryptacular==1.4.1  
iowait==0.1  
pbkdf2==1.3  
psutil==0.6.1  
psycopg2==2.4.5  
pyramid==1.4a3  
pyramid-beaker==0.7  
pyramid-debugtoolbar==1.0.3  
pyramid-exclog==0.6  
pyramid-simpleform==0.6.1  
pyramid-tm==0.5  
pyzmq==2.2.0.1  
repoze.lru==0.6  
transaction==1.3.0  
translationstring==1.1  
venusian==1.0a7  
waitress==0.8.1  
wsgiref==0.1.2  
zope.deprecation==4.0.0  
zope.interface==4.0.1  
zope.sqlalchemy==0.7.1  


# Configure Circus

# Reference
http://circus.readthedocs.org/en/0.5.2.1/usecases/