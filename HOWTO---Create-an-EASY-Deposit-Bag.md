Prerequisites
=============
* [Library of Congress tools installed](wiki/HOWTO---Create-a-Bag)

Steps
=====
1. Create a directory for the bag: `mkdir my-dataset-bag`
2. Copy or move the data files for the dataset in this directory. (Do *not* put them in a `data` subdirectory, the tool will do that for us.)
3. `bag baginplace my-dataset-bag`
4. Create a directory `metadata` in the base directory (`my-dataset-bag`)
5. Add `dataset.xml` and `files.xml` to this directory
   * `dataset.xml` must conform to the [DDM schema](https://easy.dans.knaw.nl/schemas/md/2015/12/)
   * `files.xml` does not have a formal schema. It has the following informal schema:
      * the document element is: `<files>`
      * the document element contains a `<file>` element for each file. This element has one mandatory attribute, 
        `filepath`, whose value is the path to the file relative to the bag base directory (so *including "data"*)
      * each `file` element contains dublin core ore dcterms elements. A `dcterms:format` with the MIME type of the
        file.
6. Update the checksums of the bag: `bag update my-dataset-bag`
7. Check if it is valid: `bag verifyvalid my-dataset-bag`

Remarks
=======
Creating a standard bag with the command line tools is very simple, as you can 
[see in this HOWTO](wiki/HOWTO---Create-a-Bag). However, an EASY deposit bag is special in that it contains a `metadata`
subdirectory with the dataset's metadata in the base directory. This is allowed according to BagIt specs, but I found that
the command line tools didn't always do what I expected, hence this wiki.
