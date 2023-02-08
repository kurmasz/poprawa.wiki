Notes on helpers available for writing end-to-end tests.

The methods below are in `helpers/gradebook_runner.rb`

* Use these method when referring to config and output files:
  * `test_data(file)` will return `file` prefixed with the standard directory containing test data.
     * e.g., `test_data("some_file.txt")` will return `<stuff>/spec/data/some_file.txt`
  * `test_output(file)` will return `file` prefixed with the standard output directory for test runs
     * Assume this directory can be wiped clean at any time.  Don't keep important stuff here.
  * `gh_output(file)` will return `file` prefixed with the directory of the 'extra' GitHub repo.

* Use these to set up and/or clean up
  * `clean_dir` will remove all the files from a directory. Call this _before_ running a test that will create a new file.
  * **Don't use this yet.** `clean_test_output` will clean the entire test output directory. 

* Use these to run the programs 
  * `run_workbook_builder(args)` will run the workbook builder.  
    * `args` are the command-line arguments.  
    * The `args` param is `*args`, meaning you can pass as many args as you like. 


