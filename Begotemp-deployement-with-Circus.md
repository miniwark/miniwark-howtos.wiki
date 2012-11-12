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

# Configure Circus

# Reference
http://circus.readthedocs.org/en/0.5.2.1/usecases/