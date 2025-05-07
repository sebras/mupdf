mutool
======

Run `mutool` without any arguments for summary usage.

For rendering and converting documents there are three commands available:

mutool draw
	This is the more customizable tool, but also has a more difficult set of command line options. It is primarily used for rendering a document to image files.

mutool convert
	This tool is used for converting documents into other formats, and is easier to use.

mutool trace
	This is a debugging tool used for printing a trace of the graphics device calls on a page.

There are also several tools specifically for working with PDF files:

mutool show
	A tool for displaying the internal objects in a PDF file.

mutool extract
	Extract images and embedded font resources.

mutool clean
	Rewrite PDF files. Used to fix broken files, or to make a PDF file human editable.

mutool merge
	Merge pages from multiple input files into a new PDF

mutool poster
	Divide pages of a PDF into pieces that can be printed and merged into a large poster.

mutool create
	Create a new PDF file from a text file with graphics commands.

mutool sign
	List, verify, and sign digital signatures in PDF files.

mutool info
	Prints details about objects on each page in a PDF file.

mutool pages
	Prints the size and rotation of each page in a PDF. Provides information about :ref:`MediaBox<mutool_trim_defined_boxes>`, :ref:`ArtBox<mutool_trim_defined_boxes>`, etc. for each page in a PDF file.

mutool trim
	This command allows you to make a modified version of a PDF with content that falls inside or outside of :ref:`defined boxes<mutool_trim_defined_boxes>` removed.

mutool audit
	This command generates a report on the exact usage of operators and space within a PDF file.

mutool recolor
	This command changes the colorspace of a PDF file.

mutool bake
	This command changes the colorspace of a PDF file.

mutool barcode
	This command decodes/encodes barcodes.

mutool run
	A tool for running JavaScript programs with access to the MuPDF.js functions.

	See the :doc:`/reference/javascript/index` for more.
