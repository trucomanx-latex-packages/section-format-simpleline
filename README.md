# section-format-simpleline package

Modifiy de section format

![Screenshot](screenshot.png)

## Install package
Put the `section-format-simpleline.sty` file in any of these locations

* Put the `section-format-simpleline.sty` file in the same path of main tex file, or.
* Execute the commmand:

		kpsewhich -var-value=TEXMFHOME

    and this returns the path of local tex files. By example, if returns 

		/home/username/texmf

    then, put the `section-format-simpleline.sty` file in the directory.

		/home/username/texmf/tex/latex/section-format-simpleline/section-format-simpleline.sty

## Load the package

To load the package use the next command in the preamble of main tex document.

	\usepackage{section-format-simpleline}

The command `usepackage` find the `section-format-simpleline.sty` file in the directories listed in the last section.
By other side, if we locate the `section-format-simpleline.sty` file in `/some/path`, 
the we can load the package using the next command.

	\usepackage{/some/path/section-format-simpleline}


