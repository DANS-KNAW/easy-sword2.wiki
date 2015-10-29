Prerequisites
=============
* Java 6 or higher
* Maven

Steps
=====

1. Clone the Library of Congress tools from: https://github.com/LibraryOfCongress/bagit-java.git
2. `cd` into the cloned project
3. If desired checkout a non-snapshot tag, e.g., `git checkout bagit-4.9.0`
4. Build the project: `mvn clean install`
5. Unzip the file `target/bagit-4.9.0-bin.zip` to an applications folder (e.g., `/Applications` on the Mac).
6. Add `/Applications/bagit-4.9.0/bin` to your `$PATH`.
7. Use the `bag create /path/to/new/bag /path/to/data/dir`

... or use one of the many other bag commands. See `bag --help`.

References
==========
More information is available from the [bagit-java Github project](https://github.com/LibraryOfCongress/bagit-java)