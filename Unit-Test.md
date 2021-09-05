# PHP UNIT TEST

## Introduction
Laravel is built with testing in mind. In fact, support for testing with PHPUnit is included out of the box and a phpunit.xml file is already set up for your application. The framework also ships with convenient helper methods that allow you to expressively test your applications.

By default, your application's tests directory contains two directories: Feature and Unit. Unit tests are tests that focus on a very small, isolated portion of your code. In fact, most unit tests probably focus on a single method. Tests within your "Unit" test directory do not boot your Laravel application and therefore are unable to access your application's database or other framework services.

Feature tests may test a larger portion of your code, including how several objects interact with each other or even a full HTTP request to a JSON endpoint. Generally, most of your tests should be feature tests. These types of tests provide the most confidence that your system as a whole is functioning as intended.

An ExampleTest.php file is provided in both the Feature and Unit test directories. After installing a new Laravel application, execute the vendor/bin/phpunit or php artisan test commands to run your tests.

## Creating Tests
To create a new test case, use the make:test Artisan command. By default, tests will be placed in the tests/Feature directory:

***
**php artisan make:test UserTest**
***

If you would like to create a test within the tests/Unit directory, you may use the --unit option when executing the make:test command:

***
**php artisan make:test UserTest --unit**
***

Once the test has been generated, you may define test methods as you normally would using PHPUnit. To run your tests, execute the vendor/bin/phpunit or php artisan test command from your terminal:

![PHP UNIT](https://github.com/NSU-SUM21-CSE327/CSE327-Group-01/blob/main/CSE327-UI/Testing_%20Getting%20Started%20-%20Laravel%20-%20The%20PHP%20Framework%20For%20Web%20Artisans%20-%20Google%20Chrome%209_5_2021%202_50_43%20PM%20(2).png)
