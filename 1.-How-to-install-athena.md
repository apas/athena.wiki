Dependencies: `Python 3`, `pandoc`, `pandoc-citeproc`, `pandoc-crossref`,
`pandoc-sidenote`, `less`.

In order to satisfy a missing dependency check with your system's package
manager. On macOS all dependencies are available through Homebrew. `Less` is
available through npm.

To install athena run:

1. `git clone https://github.com/apas/athena.git`
1. `python3 install.py`

The install script will check for Python 3 and Pandoc dependencies, create
and activate an appropriate virtual environment, install the pip dependencies,
and finally prompt you to customize athena with a blog title and author, a
description for the home page and sidebar, and a footer caption like:

``` {.bash}
==> Customizing athena. . .
Enter title: Athena
Enter author: Apostolos Papadopoulos
Enter home page description: A description for the homepage with a navigation bar.
Enter sidebar description: A brief description for each post with a navigation bar.
Enter footer: Footer
```

After a successful installation the script will generate a `config.py` file which
contains the values you entered when prompted and which are shared between
the Python backend and the Jinja template engine.