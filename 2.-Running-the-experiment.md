# Setting up scripts
Before running the experiment, you need to make sure that:
1. You have filled out the SSH login credentials for your given setup in the `scripts/experiment/credentials.json`-file.
2. You have set the correct names and run amounts in the last section of the `scripts/experiment/run_benchmarks.py`-file. For example: 
```python
max = 11     
            for i in range(max):
                print(f"Running iteration {i+1} of {max}")
                try:
                    main(otii, device, project, "RPi3B+", "Alpine", "python3.13", credentials["hostname"], credentials["username"], credentials["password"])
                    time.sleep(5)
                except Exception as error:
                    print(f"Something went wrong: {error}. Skipping iteration.")
                    time.sleep(10)
```
# Setting up Otii software
Before running the experiment, make sure the Otii software is open (you shouldn't be able to power the Raspberry Pi without it), that you have a project open, that you're only observing the Main power and Main current channels, and that the sampling rate for those channels are set to 10.000sps. 

# Run the experiment
You should now be able to simply run the `scripts/experiment/run_benchmarks.py` file, and the benchmarks will be run the amount of times you specified.