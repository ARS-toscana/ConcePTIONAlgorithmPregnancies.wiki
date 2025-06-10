## Verifying a Specific List of Pregnancies

To verify a specific list of pregnancies, follow these steps:

1. Open the `to_run_PA_sampling_from_list_of_ids.R` script.

2. Update the following two lines in the script:

   - **`dirinput` (line 17):**  
     Set this to the input directory path. It should match the one used in the `to_run.R` file located in the same folder.

   - **`list_of_pregnancy_id_to_be_retrieved` (line 20):**  
     Provide the list of `pregnancy_id`s you wish to verify. Example:
     ```r
     list_of_pregnancy_id_to_be_retrieved <- c("preg1", "preg2", "preg3")
     ```

3. Run the script to perform the verification.

