import time

def real_time_linear_search(arr, target):
print(f" Target to find: {target}")
print(f" Searching in List: {arr}")
print("-" * 40)

found = False
for index in range(len(arr)):
current_value = arr[index]

# Display the "thinking" process
print(f"Step {index + 1}: Checking index {index} (Value: {current_value})...", end=" ", flush=True)

# Artificial delay to simulate real-time search
time.sleep(0.8)

if current_value == target:
print(f"\n MATCH FOUND! {target} is at index {index}.")
found = True
break
else:
print(" No match.")

if not found:
print(f"\n Finished: {target} was not found in the list.")

# --- Execution ---
# An unsorted list of numbers
my_data = [12, 45, 7, 23, 56, 89, 34]
target_number = 23

real_time_linear_search(my_data, target_number)


 Output:
Target to find: 23
Searching in List: [12, 45, 7, 23, 56, 89, 34]
----------------------------------------
Step 1: Checking index 0 (Value: 12)...  No match.
Step 2: Checking index 1 (Value: 45)...  No match.
Step 3: Checking index 2 (Value: 7)...  No match.
Step 4: Checking index 3 (Value: 23)...
 MATCH FOUND! 23 is at index 3.
