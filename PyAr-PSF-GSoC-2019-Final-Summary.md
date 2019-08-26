![](https://avatars0.githubusercontent.com/u/5481605?s=70&v=4)![](https://avatars0.githubusercontent.com/u/1525981?s=70&v=4)![](https://avatars0.githubusercontent.com/u/49107024?s=70&v=4)

## GSoC 2019 Final 

### Achieved goals


* Branch py3k Update:

     * [_PR_-14 :: Merge by lukio][pr14]

[pr14]:https://github.com/PyAr/pyafipws/pull/14
* Change dependency m2crypto for [cryptography][pyca]:

    * Module [wsaa.py][wsaa]
    * Update [requirement.txt][requires]

[pyca]:https://cryptography.readthedocs.io/en/latest/
[wsaa]:https://github.com/PyAr/pyafipws/commits/gsoc-2019-final/wsaa.py
[requires]:https://github.com/PyAr/pyafipws/blob/gsoc-2019-final/requirements.txt    

* It was added in the setup
the requirements.txt installation:

    * [setup.py][setup]

    Commit
    * Setup: Agrego dependencias[`f751fe2`][dep-setup]

[setup]:https://github.com/PyAr/pyafipws/blob/gsoc-2019-final/setup.py
[dep-setup]:https://github.com/PyAr/pyafipws/commit/f751fe277c628f38aaa05e5ea2e672e8d4ca566f

* Deploy integracion continua with Travis CI:

    * [Desarrollo y pruebas][travis]    
    * [Travis file][file-travis]
    * [File to use travis with certs][build-travis]

    Last commit:

    * Travis: Actualizo travis file [`63dbdd6`][commit-travis]

[commit-travis]:https://github.com/PyAr/pyafipws/commit/63dbdd663f527bc4cb42c06c0abed13400eb9c6d
[file-travis]:https://github.com/PyAr/pyafipws/commits/gsoc-2019-final/.travis.yml
[build-travis]:https://github.com/PyAr/pyafipws/blob/gsoc-2019-final/tests/build-travis.py
    
* Tests

    * [Tests performed][tests]
    * Results:
    
        * wscot.py : SSLError- Arba web service testing would not be working.
 
        * iibb.py : SSLError- Arba web service testing would not be working.

        * wscoc.py: web service testing afip does not work. Connection cannot be established.

        * padron.py: The download does not return the correct expected file. Requests do not work.
                    
         Web services testing SENASA - ANMAT - PAMI - INSSJP:
        * Web services do not return the transaction code. 
        * trazavet.py
        * trazamed.py
        * trazaprodmed.py
        * trazafito.py
        * trazarenpre.py

[tests]:https://github.com/PyAr/pyafipws/tree/gsoc-2019-final/tests

* Code tested on multiple platforms and latest versions.

* RunTimeUnicode error occurs in a module that will not belong to the project.

#### Target not reached

* web service testing

Although the expected development was not achieved
I did initial tests and handled tools like [ladon][ladon].
 
In practice it emerged
the possibility of changing dependence
pysimplesoap by [zeep][zeep] which is a module
to generate SOAP clients.

Tests were also performed with django+spyne &
flask+spyne.

[ladon]:https://ladon.readthedocs.io/en/latest/
[zeep]:https://python-zeep.readthedocs.io/en/master/

---
Work done:
----------

* [gsoc-2019-final][2019]

* [compare branchs initial py3k with gsoc-2019-final][compare]

* [all commits][ac]


[travis]:https://travis-ci.org/NicolasSandoval/pyafipws/branches
[compare]:https://github.com/PyAr/pyafipws/compare/py3k...PyAr:gsoc-2019-final
[2019]:https://github.com/PyAr/pyafipws/tree/gsoc-2019-final
[ac]:https://github.com/PyAr/pyafipws/commits/gsoc-2019-final?before=fbf06379debe2b25d0fd0e86c131f237e2abef68+35
