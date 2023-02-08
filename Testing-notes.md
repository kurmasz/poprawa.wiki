## Running the tests
* To run all tests, run `rspec` from the project root.
* To run a specific test by line number, run `rspec spec/file_name_spec.rb:line_number` from the project root.
   * e.g., `rspec spec/gh_progress_report/file_management_spec.rb:14`
* If you prefix the command with `DEBUG=true` the tests will print extra debug information, including:
  * The command to be run.  (Thus, you can run the program on your own while debugging.)
  * The standard output
  * The standard error

## Writing tests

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


