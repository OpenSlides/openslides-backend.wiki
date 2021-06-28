## Creating the profiling file

Profiling of the backend tests can be done in two ways: using the default python profiler or the [pytest-profiling](https://pypi.org/project/pytest-profiling/) package.

### Python profiler

Inside the backend container, execute `python -m cProfile -o profile -m pytest`. This runs all tests and outputs it to a `pstats` file named `profile`.

### pytest-profiling

Inside the backend container, execute `pip install pytest-profiling`. This should fail with the following error:
```
ERROR: Could not install packages due to an EnvironmentError: [Errno 13] Permission denied: '/usr/local/bin/gprof2dot'
```
This is because we don't have permissions for the mentioned folder and that's okay, because `gprof2dot` is not necessarily needed for our purposes. Just run the command again, it should succeed this time. Now you can execute
```
pytest --profile
```
This creates a `prof` directory with `pstats` files for each test along with a `combined.prof` file, which contains all results combined into one file.

## Analyzing the output

(Hint: you can copy the file to your host system with `docker cp <containerId>:/file/path/within/container /host/path/target`)

You can either analyze the files with the python `pstats` module (https://docs.python.org/3/library/profile.html#module-pstats), e.g.:
```
import pstats
p = pstats.Stats('profile')
p.strip_dirs()
p.sort_stats('cumtime')
p.print_stats(50)
```
To get a visual representation, `gprof2dot` (https://github.com/jrfonseca/gprof2dot) is the program of choice. See the github page for installation and requirements. You can then convert your `pstats` file into a call graph with the following command:
```
gprof2dot -f pstats <filename> | dot -Tpng -o output.png
```
This graph can then be used for further analyses.

## Results

The results may differ slightly based on which method you used above, but the general gist should be the same. Currently (June 2021), about 80% of total time are used for HTTP requests issued by `truncate_db` (~34%), `login` (~24%) or `write` (~21%). Therefor, trying to optimize other code places (the other 20%) is not really worth it for now.