.. image:: doc/logo_small.png
   :alt: JPype logo
   :align: center

JPype
=====
   
|implementation|  |pyversions|  |javaversions|  |jvm|  |platform|  |license|

JPype is a Python module to provide full access to Java from 
within Python. It allows Python to make use of Java only libraries,
exploring and visualization of Java structures, development and testing
of Java libraries, scientific computing, and much more.  By gaining 
the best of both worlds using Python for rapid prototyping and Java
for strong typed production code, JPype provides a powerful environment
for engineering and code development.  

This is achieved not through re-implementing Python, as
Jython has done, but rather through interfacing at the native
level in both virtual machines. This shared memory based 
approach achieves decent computing performance, while providing the
access to the entirety of CPython and Java libraries.

:Code: `GitHub
 <https://github.com/jpype-project/jpype>`_
:Issue tracker: `GitHub Issues
 <https://github.com/jpype-project/jpype/issues>`_
:Discussions: `GitHub Discussions
 <https://github.com/jpype-project/jpype/discussions>`_
:Documentation: `Python Docs`_
:License: `Apache 2 License`_
:Build status:  |TestsCI|_ |Docs|_
:Quality status:  |Codecov|_ |codeql|_
:Version: |PypiVersion|_ |Conda|_

The work on this project began on `Sourceforge <http://sourceforge.net/projects/jpype/>`__.
LLNL-CODE- 812311

Commercial support
------------------

Independent commercial support for JPype is offered by maintainer
Martin K. Scherer, personally: migrations from JayDeBeApi to
``jpype.dbapi2``, testing of your JPype usage against new Python and
JDK releases, and priority handling of your issues.  Contact:
see `Martin's GitHub profile <https://github.com/marscher>`__.

This offer is separate from the JPype project and is not endorsed by
Lawrence Livermore National Laboratory or any other maintainer's
employer, and it does not commit the time of other maintainers.
Changes to JPype itself are free, go through the normal review process
like every other contribution, and are not for sale.


.. |alerts| image:: https://img.shields.io/lgtm/alerts/g/jpype-project/jpype.svg?logo=lgtm&logoWidth=18
.. _alerts: https://lgtm.com/projects/g/jpype-project/jpype/alerts/
.. |codeql| image:: https://github.com/jpype-project/jpype/actions/workflows/codeql.yml/badge.svg
.. _codeql: https://github.com/jpype-project/jpype/security/code-scanning
.. _lgtm_cpp: https://lgtm.com/projects/g/jpype-project/jpype/context:cpp
.. |PypiVersion| image:: https://img.shields.io/pypi/v/Jpype1.svg
.. _PypiVersion: https://badge.fury.io/py/JPype1
.. |Conda| image:: https://img.shields.io/conda/v/conda-forge/jpype1.svg
.. _Conda: https://anaconda.org/conda-forge/jpype1
.. |TestsCI| image:: https://github.com/jpype-project/jpype/actions/workflows/build.yml/badge.svg?branch=master
.. _TestsCI: https://github.com/jpype-project/jpype/actions/workflows/build.yml?query=branch%3Amaster
.. |Docs| image:: https://img.shields.io/readthedocs/jpype.svg
.. _Docs: http://jpype.readthedocs.org/en/latest/
.. |Codecov| image:: https://codecov.io/gh/jpype-project/jpype/branch/master/graph/badge.svg
.. _Codecov: https://codecov.io/gh/jpype-project/jpype
.. |implementation| image:: https://img.shields.io/pypi/implementation/jpype1.svg
.. |pyversions| image:: https://img.shields.io/pypi/pyversions/jpype1.svg
.. |javaversions| image:: https://img.shields.io/badge/java-11%20%7C%2017%20%7C%2021%20%7C%2025-purple.svg
.. |jvm| image:: https://img.shields.io/badge/jvm-Open%20%7C%20Oracle%20%7C%20Corretto-purple.svg
.. |platform| image:: https://img.shields.io/conda/pn/conda-forge/jpype1.svg
.. |license| image:: https://img.shields.io/github/license/jpype-project/jpype.svg
.. _Apache 2 License: https://github.com/jpype-project/jpype/blob/master/LICENSE
.. _Python Docs: http://jpype.readthedocs.org/en/latest/

SPDX-License-Identifier: Apache-2.0
