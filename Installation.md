# Simple installation

The simplest way to install this module is:
```
pip install qpsolvers
```
You can add the ``--user`` parameter for a user-only installation.

# Advanced installation

## Virtualenv

The following instructions can be applied for use with [Virtualenv](https://virtualenv.pypa.io):

```
virtualenv -p /usr/bin/python2.7 qpsolvers_env
source qpsolvers_env/bin/activate
cd qpsolvers_env
git clone https://github.com/stephane-caron/qpsolvers
cd qpsolvers
pip install Cython numpy scipy
pip install -r requirements.txt
```

Finally, you can run `deactivate` to exit virtualenv.