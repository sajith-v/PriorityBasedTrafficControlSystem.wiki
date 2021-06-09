**Prerequisites Installation Command :**
`sudo apt-get g++ python python-dev mercurial`
`-bin libgsl0-dev libgsl0ldbl flex bison sqlite3`
`libsqlite3-dev libxml2 libxml2-dev libgtk20-0`
`libgtk20-dev texlive texlive-latex-extra`
`texlive-generic-extra texlive-generic-recommended`
`texlive texlive-latex-extra`
`texlive-extra-utils texlive-generic-recommended`
`texi2html python-pygraphviz python-kiwi`
`python-pygoocanvas libgoocanvas-dev python-pygccxml`


**Downloading NS-3 Using Mercurial:**
`cd mkdir repos`
`cd repos hg clone http://code.nsnam.org/ns-3-allinone`
`./download.py -n ns-3.24.1`
Building ns-3 with build.py : To build NS-3 and enable examples in NS-3, run
`./build.py --enable-examples --enable-tests`

Configuration with waf :
`./waf -d debug --enable-examples --enable-tests configure`
Validating : To verify the instalation, run
`./test.py`




