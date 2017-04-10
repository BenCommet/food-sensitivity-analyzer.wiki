# Background

<p>The server is implemented in what's called a "LAMP" stack.
LAMP is simply an acronym for (L)inux, (A)pache, (M)ySQL and (P)HP.
That is, an Apache server running on a Linux machine, that hosts PHP programs connected to a MySQL database.
You can setup the machine and Apache server on your own, or you can use the already-set-up Apache server on the GVSU EOS Student web space (http://www.cis.gvsu.edu/eosarchitecture-student-web-space/). </p>

<p>As per the instructions at that link, just include the PHP file you want to use as the server (ours is FSArequest.php) in the 'public_html' folder. In that PHP file, you'll need to connect to a database that you have on EOS (ask the current EOS administrator to set up your MySql account).</p>