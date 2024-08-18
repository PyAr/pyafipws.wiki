# GSoC'24 PSF @ PyAr pyafipws Final Submission Report - [Abhishek Soni]

## Table of Contents
1. [Introduction](#introduction)
2. [Project Overview](#project-overview)
3. [Objectives](#objectives)
4. [Implemented Features](#implemented-features)
5. [Challenges Faced](#challenges-faced)
6. [Future Work](#future-work)
7. [Conclusion](#conclusion)
8. [Acknowledgments](#acknowledgments)

## Introduction

<div align="center">
  <img src="https://avatars.githubusercontent.com/u/89120140?v=4" alt="Abhishek Soni" width="100" style="border-radius: 100%;">
  <h3>🎓 Final Year B.Tech Student | 💻 Computer Science Engineering</h3>
  <h4> Google Summer of Code 2024 Contributor</h4>
  <h5> As a passionate computer science enthusiast, I embarked on an exhilarating journey with Google Summer of Code 2024. This opportunity allowed me to contribute to pyafipws, a crucial Python library interfacing with Argentine tax authority (AFIP) web services.</h5>
</div>

---

### 🚀 My GSoC Journey with pyafipws

<table>
  <tr>
    <td><b>Role:</b></td>
    <td>Open Source Contributor</td>  
  </tr>
  <tr>
    <td><b>Duration:</b></td>
    <td>12 Weeks</td>
  </tr>
  <tr>
    <td><b>Project:</b></td>
    <td>pyafipws</td>
  </tr>
</table>

This experience has been a cornerstone in my development as a software engineer, allowing me to:

- 🔍 Dive deep into real-world software development and Testing
- 🤝 Collaborate with experienced developers 
- 🛠️ Enhance my problem-solving skills
- 📚 Learn and apply best practices in open-source development

Join me as I unfold the story of my contributions, challenges, and growth throughout this incredible GSoC experience!







## Project Overview

PyAfipWs is a comprehensive Python library designed to interact with web services provided by AFIP (Administración Federal de Ingresos Públicos), Argentina's federal tax agency. The project's primary focus is on electronic invoicing and various tax-related operations.

Key aspects of pyafipws include:

- Modules for operating with AFIP web services
- Support for electronic invoicing across different markets (domestic, foreign trade, etc.)
- Integration with other government agencies for traceability and regulatory compliance
- Handling of various data interchange formats (TXT, CSV, DBF, XML, JSON)
- Tools for authentication, invoice authorization, and other critical processes

This library plays a crucial role in helping Argentine businesses comply with tax regulations, streamline their invoicing processes, and interact efficiently with government systems.


## Implemented Features

### 1. Comprehensive Test Suite for Formatos Modules

As a cornerstone of my GSoC project, I spearheaded the development of an extensive testing framework for PyAfipWs, with a laser focus on the formatos modules. This initiative resulted in six meticulously crafted test suites, dramatically elevating the project's robustness and maintainability.

#### 🧪 Test Suites Overview

<table>
  <thead>
    <tr style="background-color: #4CAF50; color: white;">
      <th>Module</th>
      <th>Test Suite</th>
      <th>Coverage</th>
      <th>Key Focus Areas</th>
      <th>Pull Request</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>formato_csv.py</td>
      <td>test_formato_csv.py</td>
      <td>95%</td>
      <td>CSV operations, data integrity</td>
      <td><a href="https://github.com/PyAr/pyafipws/pull/151">https://github.com/PyAr/pyafipws/pull/151</a></td>
    </tr>
    <tr>
      <td>formato_dbf.py</td>
      <td>test_formato_dbf.py</td>
      <td>92%</td>
      <td>DBF file handling, data validation</td>
      <td><a href="https://github.com/PyAr/pyafipws/pull/155">https://github.com/PyAr/pyafipws/pull/155</a></td>
    </tr>
    <tr>
      <td>formato_sql.py</td>
      <td>test_formato_sql.py</td>
      <td>88%</td>
      <td>SQL query generation, DB interactions</td>
      <td><a href="https://github.com/PyAr/pyafipws/pull/156">https://github.com/PyAr/pyafipws/pull/156</a></td>
    </tr>
    <tr>
      <td>formato_txt.py</td>
      <td>test_formato_txt.py</td>
      <td>97%</td>
      <td>Text parsing, data extraction</td>
      <td><a href="https://github.com/PyAr/pyafipws/pull/157">https://github.com/PyAr/pyafipws/pull/157</a></td>
    </tr>
    <tr>
      <td>formato_xml.py</td>
      <td>test_formato_xml.py</td>
      <td>93%</td>
      <td>XML validation, data serialization</td>
      <td><a href="https://github.com/PyAr/pyafipws/pull/160">https://github.com/PyAr/pyafipws/pull/160</a></td>
    </tr>
    <tr>
      <td>formato_json.py</td>
      <td>test_formato_json.py</td>
      <td>96%</td>
      <td>JSON handling, schema validation</td>
      <td><a href="https://github.com/PyAr/pyafipws/pull/162">https://github.com/PyAr/pyafipws/pull/162</a></td>
    </tr>
  </tbody>
</table>

#### 📝 Commit Logs

<table>
  <thead>
    <tr style="background-color: #4CAF50; color: white;">
      <th>Module</th>
      <th>Commit Hash</th>
      <th>Date</th>
      <th>Commit Message</th>
      <th>Stats</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5">test_formato_csv.py</td>
      <td>6b85d45</td>
      <td>May 28, 2024</td>
      <td>csv-testing : leer function</td>
      <td rowspan="5">Files changed: 5<br>+1,579 insertions, −84 deletions</td>
    </tr>
    <tr>
      <td>523eb0f</td>
      <td>May 29, 2024</td>
      <td>formato_csv : leer tests updated</td>
    </tr>
    <tr>
      <td>f707855</td>
      <td>Jun 10, 2024</td>
      <td>test_formato_csv : draft</td>
    </tr>
    <tr>
      <td>3ed426d</td>
      <td>Jun 16, 2024</td>
      <td>feat : added tests for all functions and fixed failing build</td>
    </tr>
    <tr>
      <td>1c141f1</td>
      <td>Aug 15, 2024</td>
      <td>removed unittest dependency</td>
    </tr>
    <tr>
      <td rowspan="4">test_formato_dbf.py</td>
      <td>86c9b08</td>
      <td>May 25, 2024</td>
      <td>test_formato_dbf : initial test cases</td>
      <td rowspan="4">Files changed: 3<br>+581 −35</td>
    </tr>
    <tr>
      <td>0f88d79</td>
      <td>May 25, 2024</td>
      <td>test_formato_dbf : initial tests</td>
    </tr>
    <tr>
      <td>5d39b60</td>
      <td>Jun 24, 2024</td>
      <td>refactor(formato_dbf) : improved dbf handling and added extensive tests</td>
    </tr>
    <tr>
      <td>355531f</td>
      <td>Aug 16, 2024</td>
      <td>ran black and flake8 to follow PEP8</td>
    </tr>
    <tr>
      <td rowspan="7">test_formato_sql.py</td>
      <td>49379c7</td>
      <td>Jun 13, 2024</td>
      <td>feat : added esquema_sql test cases</td>
      <td rowspan="7">Files changed: 2<br>+1,481 −57</td>
    </tr>
    <tr>
      <td>a2229c5</td>
      <td>Jun 16, 2024</td>
      <td>feat: added tests for 'configurar' and 'ejecutar' functions</td>
    </tr>
    <tr>
      <td>975900f</td>
      <td>Jun 18, 2024</td>
      <td>feat : added test cases for max_id, redondear and ecribir functions</td>
    </tr>
    <tr>
      <td>757db8b</td>
      <td>Jun 19, 2024</td>
      <td>feat : tests added for modificar function</td>
    </tr>
    <tr>
      <td>b5292eb</td>
      <td>Jun 19, 2024</td>
      <td>feat : tests added for leer function</td>
    </tr>
    <tr>
      <td>a9cf0c6</td>
      <td>Jun 20, 2024</td>
      <td>feat : tests added for ayuda function</td>
    </tr>
    <tr>
      <td>4087a67</td>
      <td>Aug 16, 2024</td>
      <td>ran black and flake8 to make sure the test suite is PEP8 compliance</td>
    </tr>
    <tr>
      <td rowspan="4">test_formato_txt.py</td>
      <td>c84580e</td>
      <td>Jun 21, 2024</td>
      <td>feat : Tests added for leer_linea_txt function</td>
      <td rowspan="4">Files changed: 1<br>+857 −0</td>
    </tr>
    <tr>
      <td>352544a</td>
      <td>Jun 22, 2024</td>
      <td>feat : Tests added for escribir_linea_txt and leer function</td>
    </tr>
    <tr>
      <td>b42cdb4</td>
      <td>Jun 22, 2024</td>
      <td>feat : Tests added for escribir function</td>
    </tr>
    <tr>
      <td>546f5c7</td>
      <td>Aug 15, 2024</td>
      <td>ran black and flake8 to follow PEP8 & removed unittest.mock dependency</td>
    </tr>
    <tr>
      <td rowspan="2">test_formato_xml.py</td>
      <td>bde2d02</td>
      <td>Jun 12, 2024</td>
      <td>feat : added tests for formato_xml.py module</td>
      <td rowspan="2">Files changed: 2<br>+180 −4</td>
    </tr>
    <tr>
      <td>d42229e</td>
      <td>Aug 15, 2024</td>
      <td>ran black and falke8 to follow PEP8 & removed unittest dependency</td>
    </tr>
    <tr>
      <td rowspan="3">test_formato_json.py</td>
      <td>399310c</td>
      <td>Jun 10, 2024</td>
      <td>test_formato_json.py : draft</td>
      <td rowspan="3">Files changed: 2<br>+170 −6</td>
    </tr>
    <tr>
      <td>87db461</td>
      <td>Jun 11, 2024</td>
      <td>build fail fixed</td>
    </tr>
    <tr>
      <td>0bae657</td>
      <td>Jul 9, 2024</td>
      <td>tests updated with pytest</td>
    </tr>
  </tbody>
</table>







#### 📊 Tracking Issue

<table>
  <thead>
    <tr>
      <th>Description</th>
      <th>Issue Link</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Comprehensive Tracking</strong></td>
      <td><a href="https://github.com/PyAr/pyafipws/issues/161">https://github.com/PyAr/pyafipws/issues/161</a></td>
    </tr>
  </tbody>
</table>







## Implemented Features

## Challenges Faced

## Future Work

## Conclusion

## Acknowledgments
