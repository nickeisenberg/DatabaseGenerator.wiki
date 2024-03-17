The goal of this repo is to help people get practice with SQL. There are plenty
of online resources for this however, this repo will allow you practice on your
own machine, %100 locally. The generation of a database will give the user the
opportunity to become familiar with.

* Python and SQL integration,
* creation of a SQL server, ie mysql, postgresql, sqlite, etc.,
* SQLAlchemy,
* connecting the SQL server to SQLAlchemy through engines,
* SQL syntax.

Often, online tutorial-sites have a built-in SQL interpreter as well
as built in databases and so only the last bullet point above is 
addressed. Below are the listed subdirectories that correspond to a 
database generator.

# Installation
```
git clone https://github.com/nickeisenberg/DatabaseGenerator.git
cd DatabaseGenerator
python3 -m venv db_generator
source db_generator/bin/activate
pip install -r dependencies.txt
pip install .
```

# Usage
See...
1. [investor_returns](https://github.com/nickeisenberg/DatabaseGenerator/wiki/investor_returns) 
2. [parents_and_children](https://github.com/nickeisenberg/DatabaseGenerator/wiki/parents_and_children) 
