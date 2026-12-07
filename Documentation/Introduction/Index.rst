.. include:: /Includes.rst.txt
.. _introduction:

============
Introduction
============

**Content Blocks** is a simple, **component-based** approach to defining
Content Elements, Page Types and Record Types in TYPO3. Each
Content Block is defined in its own YAML file, thereby hiding more complex low-level
code while adhering to best practices and producing
significantly less boilerplate code.

.. note::

   Content Blocks started out as a layer on top of TYPO3, which it still is. The
   long-term goal is to fully integrate the Content Block concept into the Core.
   Some knowledge of the Core API is useful to understand the functionality of
   this extension and how to customize it.

For more technical, historical and conceptual insights into Content Blocks we
recommend reading:

*  :ref:`About Content Elements <about_content_elements>`
*  :ref:`Defining Content Types the Core way <core-content-types>`
*  :ref:`History <cb_history>`

.. _introduction-quick-start:

Quick start
===========

If you use the `Site Package Builder <https://get.typo3.org/sitepackage/new/>`_
while working through the "Site Package Tutorial", the site package that is
generated contains two Content Blocks. See also the
`Custom Content Blocks chapter in the Site Package Tutorial <https://docs.typo3.org/permalink/t3sitepackage:content-blocks>`_.

.. _introduction-definition:

Definition
==========

The goal is to **encapsulate** resources belonging to a Content Block
inside one **component**. This produces re-usable components which can easily be
copy-and-pasted into other projects.

..  card::
    :class: mb-4

    ..  directory-tree::
        :level: 3

            *   :path:`my-content-block`

                *   :path:`assets`

                    *   :file:`icon.svg`

                *   :path:`language`

                    *   :file:`labels.xlf`

                *   :path:`templates`

                    *   :file:`backend-preview.fluid.html`
                    *   :file:`frontend.fluid.html`

                *   :file:`config.yaml`
                *   :file:`setup.typoscript`
                *   :file:`page.tsconfig`

*  Learn more about the :ref:`definition of a Content Block <cb_definition>`

.. _introduction-config:

config.yaml
===========

This file is the **basis** of the definition. It defines **exactly** one
Content Type. Using YAML over PHP allows a wider range of people to
modify Content Blocks without needing a developer.

.. code-block:: yaml
   :caption: EXT:some_extension/ContentBlocks/ContentElements/content-block-name/config.yaml

    name: vendor/content-block-name
    fields:
      - identifier: my_text_field
        type: Text

*  Refer to the :ref:`YAML reference <yaml_reference>` for a complete overview.
*  Learn more about :ref:`reusing fields <cb_reuse_existing_fields>`

.. _introduction-registration:

Registration
============

A Content Block is registered by simply placing it in a
folder in a loaded extension in your TYPO3 instance.
Which folder depends on the content type.

..  card::
    :class: mb-4

    ..  directory-tree::
        :level: 4

            *   :path:`my_extension`

                *   :path:`Classes`

                *   :path:`Configuration`

                *   :path:`ContentBlocks`

                    *   :path:`ContentElements`

                        *   :path:`content-block-1`
                        *   :path:`content-block-2`

                    *   :path:`PageTypes`

                        *   :path:`content-block-3`
                        *   :path:`content-block-4`

                    *   :path:`RecordTypes`

                        *   :path:`content-block-5`
                        *   :path:`content-block-6`

                *   :file:`ext_emconf.php`
                *   :file:`composer.json`

*  Kickstart a Content Block with the :ref:`make:content-block command <cb_skeleton>`
*  Learn more about the :ref:`registration process <cb_installation>`

.. _introduction-terminology:

Terminology
===========

**Content Blocks** is the name of the extension and generates the code for the Core API.

A single **Content Block** is a small chunk of information, which defines exactly one Content Type.

A **Content Type** is an entity in TYPO3 which defines a set of fields and their behavior.

A **Content Element** is a special Content Type which has a frontend rendering definition.

A **Page Type** is a special Content Type which defines the behavior of a web page.

A **Record Type** is a generic Content Type.

..  uml::

    object ContentBlock
    object ContentType
    object ContentElement
    object PageType
    object RecordType

    ContentBlock <|-- ContentType
    ContentType <|-- ContentElement
    ContentType <|-- PageType
    ContentType <|-- RecordType
