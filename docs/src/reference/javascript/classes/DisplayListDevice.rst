
.. _Classes_DisplayListDevice:

DisplayListDevice
===================


|constructors_tag|

.. method:: DisplayListDevice(displayList:DisplayList)

    Create a device for recording onto a display list.

    :arg displayList: `DisplayList`.

    :return: `DisplayListDevice`.

    .. code-block:: javascript

        var myDisplayList = new mupdf.DisplayList([0,0,100,100]);
        var displayListDevice = new mupdf.DisplayListDevice(myDisplayList);
