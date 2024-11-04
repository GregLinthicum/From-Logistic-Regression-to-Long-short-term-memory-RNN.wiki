[Machine Learning in Cybersecurity: A Guide](https://resources.sei.cmu.edu/asset_files/TechnicalReport/2019_005_001_633597.pdf) [Douglas C. Schmidt](https://insights.sei.cmu.edu/sei_blog/2020/01/the-latest-work-from-the-sei-penetration-testing-artificial-intelligence-and-incident-management.html)

[Feature_Extraction_NIDS](http://atkison.cs.ua.edu/papers/Feature_Extraction_NIDS_Control_System.pdf)

[ciphey - decriptor](https://github.com/ciphey/ciphey)

[Fuzz Testing](https://github.com/susperius/icisc_rnnfuzz)

[AWS Deep Learning Containers (1 Nov. 2021)](https://www.youtube.com/watch?v=qAFUQwTFnkY)

### SAST, DAST, IAST, OWASP tools

## SAST  (Static Application Security Testing)
CI
* Nessus - Jenkins, GitLab CI, CircleCI, Harness, Tenable Web App Scanning
* Snyk - Jenkins, GitHub Actions, GitLab CI/CD, CircleCI, Azure Pipelines, Bitbucket Pipelines **(AI)**
* Raven - GitHub Actions
* QualysGuard - Jenkins,  GitLab CI, Bamboo, Azure DevOps, Bitbucket Pipelines
* Nexpose - Jenkins,  GitLab CI, Bamboo, Azure DevOps
-----------
* Checkmarks - IDEs:  IntelliJ IDEA, Eclipse, and Visual Studio **(AI)**
* SonarQube  - IDEs: Visual Studio, Eclipse, and IntelliJ IDEA
* Fortify Static Code Analyzer - IDEs: Eclipse and Visual Studio
* Veracode - IDEs: VS, VSC, Eclipse, InteliJ IDEA; repos: Bitbucket, GitLab, GitHub, Azure Repos **(AI)**
* Coverity - IDEs:  IntelliJ IDEA, Eclipse, and Visual Studio, NetBins, Android Studio; Jenkins, Azure DevOps, GitLab CI, Bamboo; full repo scans:Subversion(SVN), Bitbucket, GitLab, GitHub
* Klocwork - IDEs: Eclipse and Visual Studio


## DAST (Dynamic Application Security Testing)
### Commercial DAST Tools
* Acunetix - Known for its comprehensive scanning capabilities and ease of use.  **(AI)**
* Netsparker - Offers automated security testing with proof-based scanning.  **(AI)**
* Veracode - Provides a wide range of security testing services, including DAST. **(AI)**
* IBM AppScan - A robust tool with extensive reporting and integration options.
* Rapid7 AppSpider - Focuses on dynamic application security testing with detailed vulnerability reports.
* Micro Focus Fortify WebInspect - Known for its deep scanning capabilities and integration with other security tools.

### Open Source DAST Tools
* OWASP ZAP (Zed Attack Proxy) - One of the most popular open source DAST tools, maintained by the OWASP community.
* Arachni - A feature-rich, modular web application security scanner.
* Wapiti - A command-line tool that performs black-box scans to detect vulnerabilities.
* Nikto - A web server scanner that checks for various vulnerabilities.
* Vega - An open source web security scanner and testing platform.
* Skipfish - A web application security reconnaissance tool.

## IAST (Interactive Application Security Testing) 
* Fortify on Demand by OpenText - A cloud-based solution that offers extensive security testing, including IAST.
* [Invicti - Combines DAST and IAST for enhanced vulnerability detection and reduced false positives](https://expertinsights.com/insights/the-top-interactive-application-security-testing-iast-tools/)
* HCL AppScan - Known for its comprehensive security testing capabilities, including IAST, Eclipse and Visual Studio.
* Synopsys Seeker - Offers deep code analysis and real-time feedback on security vulnerabilities,  Eclipse and IntelliJ.
* Contrast Assess - Provides real-time vulnerability detection and integrates seamlessly with CI/CD pipelines,  Eclipse and IntelliJ.

## OWASP (Open Web Application Security Project) 
* OWASP ZAP (Zed Attack Proxy):A widely-used open source DAST tool that helps find security vulnerabilities in web applications during development and testing.   **(AI)**
* OWASP Dependency-Check: A software composition analysis tool that identifies project dependencies and checks if there are any known, publicly disclosed vulnerabilities.
* OWASP Dependency-Track: A tool that allows organizations to identify and reduce risk in the software supply chain by tracking dependencies and their associated vulnerabilities.
* OWASP SonarQube Plugin: Integrates with SonarQube to provide static analysis for security vulnerabilities, leveraging OWASP rules.
* OWASP Security Knowledge Framework (SKF): An open source web application that helps developers learn and integrate secure coding practices into their projects.
* OWASP ESAPI (Enterprise Security API): A library of security controls that help developers build secure applications by providing a set of APIs for common security tasks.
* OWASP DefectDojo: An open source application vulnerability management tool that helps manage security findings and streamline the remediation process.


-------
* [XML_External_Entity_Prevention_Cheat_Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html)
* [Code Warrior drills](https://help.securecodewarrior.com/hc/en-us/articles/360036439391-Engagement-Cheat-Sheet-Assessment-Edition)
* [A01_2021-Broken_Access_Control CheatSheet](https://github.com/OWASP/Top10/blob/master/2021/docs/A01_2021-Broken_Access_Control.md)
* [Flaws](http://flaws.cloud/hint1.html)
* [OWSAP WebGoat](https://owasp.org/www-project-webgoat/)
* [2021 PROBLEM #1::Broken_Access_Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
* [CWE Common Weakness Enumeration](https://cwe.mitre.org/) [Hackerone](https://www.hackerone.com/vulnerability-management/cwe-common-weakness-enumeration-and-cwe-top-25-explained) [cwe-details](https://www.cvedetails.com/cwe-details/706/Use-of-Incorrectly-Resolved-Name-or-Reference.html)
* [Common Vulnerabilities and Exposures (CVE®) Program](https://www.cve.org/)
* [NIST](https://nvd.nist.gov/vuln#)
* [AWSAP AASVS:  Application Security Verification Standard](https://owasp.org/www-project-developer-guide/release/verification/guides/application_security_verification_standard/)
* [OWASP SecurityRAT](https://owasp.org/www-project-securityrat/)
* [OWASP Application Verification Standard](https://wiki.owasp.org/images/d/d4/OWASP_Application_Security_Verification_Standard_4.0-en.pdf)
* [Code Warrior](https://help.securecodewarrior.com/hc/en-us/articles/360036376172-Certification-Program-Overview)
