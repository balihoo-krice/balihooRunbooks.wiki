Laptop Setup is as Follows:

Get Mac laptop, username, password from PC support person

Keep track on a piece of paper all userids and logins used.  
* userid for Balihoo is first-initial+lastname@balihoo.com 
* userid for Engine is first.last@enginegroup.com  

Install and/or Verify installation of Mac software required for development:
* Sublime and/or Intellij IDEA editor(s)
* Outlook
* Slack (Apple appstore)
* Iterm2 https://iterm2.com
* VLC
* Microsoft Remote Desktop Connection (appstore)
* Acrobat Reader DC (adobe.com)
* Cisco Webex
* Chrome browser extension, “Authy”

## Open a terminal session in iterm2
* you need your default bash shell to be version 4.x+ even though the default one is 3.x.  Yes, this is a pain.  The reason is that bash project switched to a new open source license which requires anyone using it to provide a path to rebuild or modify it.  This is troublesome for Apple, apparently.
* Install homebrew, use https://www.howtogeek.com/211541/homebrew-for-os-x-easily-installs-desktop-apps-and-terminal-utilities/
* brew install wget
* brew install git
* brew install pyenv
* get a copy of the sw-aws and sw-aws-role files and put them into your home directory.
* once you install it, add the following to your .bashrc file:
<pre>
alias findinpy='find . -name "*.py" | xargs egrep '
alias dir="ls -alh"
export PATH=$HOME/.pyenv/bin:/usr/local/bin:$PATH
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
export PS1="[\h:\w]\[$(tput sgr0)\] "
source ~/work/aws-shell-functions/sw-aws
source ~/work/aws-shell-functions/sw-aws-role
alias free="top -l 1 -s 0 | grep PhysMem"
</pre>


Pyenv - see:  https://github.com/balihoo/blambda/blob/develop/README.md

<pre>
Virtualenv
Pyenv install 3.6.1
Pyenv install 2.7  (will pick up latest 2.7 version)
Pyenv local 3.6.1
pip install PyYAML  appdirs arrow beautifulsoup4 bingads boto3  botocore  \
certifi chardet checksumdir docutils enum34 future google-api-python-client \
httplib2 idna jmespath jsonschema oauth2client packaging pendulum pg8000 \
phonenumbers pyasn1 pyasn1-modules pylru pyparsing pysocks python-dateutil \
python-memcached python_memcached pytz pytzdata requests requests-file rsa \
s3fs s3transfer setuptools six suds-jurko tldextract tzlocal uritemplate \
urllib3 xmltodict
</pre>

For the list of setups in the below case, attempt to login to each of the URL’s and validate your credentials.  https://jira.office.balihoo.com/browse/HUB-1639
Use remote desktop connection to login



