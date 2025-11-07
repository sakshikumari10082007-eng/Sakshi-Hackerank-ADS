def solveMeFirst(a,b):
	# Hint: Type return a+b below


num1 = int(input())
num2 = int(input())
res = solveMeFirst(num1,num2)
print(res)

def simpleArraySum(ar):
    # Write your code here





    

if __name__ == '__main__':
    fptr = open(os.environ['OUTPUT_PATH'], 'w')

    ar_count = int(input().strip())

    ar = list(map(int, input().rstrip().split()))

    result = simpleArraySum(ar)

    fptr.write(str(result) + '\n')

    fptr.close()





    #!/bin/python3

import math
import os
import random
import re
import sys

#
# Complete the 'birthdayCakeCandles' function below.
#
# The function is expected to return an INTEGER.
# The function accepts INTEGER_ARRAY candles as parameter.
#

def birthdayCakeCandles(candles):
    # Write your code here

if __name__ == '__main__':
    fptr = open(os.environ['OUTPUT_PATH'], 'w')

    candles_count = int(input().strip())

    candles = list(map(int, input().rstrip().split()))

    result = birthdayCakeCandles(candles)

    fptr.write(str(result) + '\n')

    fptr.close()





def timeConversion(s):
    hour = int(s[:2])
    minutes_seconds = s[2:8]
    period = s[-2:]

    if period == 'AM':
        if hour == 12:
            hour = 0
    else:  # PM
        if hour != 12:
            hour += 12

    return "{:02d}{}".format(hour, minutes_seconds)

# Example usage:
s = input().strip()
print(timeConversion(s))




def bonAppetit(bill, k, b):
    # Calculate the total cost of items Anna actually ate
    total_shared = sum(bill) - bill[k]
    
    # Anna's fair share
    anna_share = total_shared // 2
    
    # Determine if she was overcharged
    if b == anna_share:
        print("Bon Appetit")
    else:
        print(b - anna_share)

# Read input in the format described
n, k = map(int, input().split())
bill = list(map(int, input().split()))
b = int(input())

# Call the function
bonAppetit(bill, k, b)






def sockMerchant(n, ar):
    # Count socks by color
    color_count = {}
    for sock in ar:
        if sock in color_count:
            color_count[sock] += 1
        else:
            color_count[sock] = 1
    
    # Count pairs
    pairs = 0
    for count in color_count.values():
        pairs += count // 2
    
    return pairs

# Read input
n = int(input())
ar = list(map(int, input().split()))

# Call the function and print the result
print(sockMerchant(n, ar))





def sockMerchant(n, ar):
    # Count socks by color
    color_count = {}
    for sock in ar:
        if sock in color_count:
            color_count[sock] += 1
        else:
            color_count[sock] = 1
    
    # Count pairs
    pairs = 0
    for count in color_count.values():
        pairs += count // 2
    
    return pairs

# Read input
n = int(input())
ar = list(map(int, input().split()))

# Call the function and print the result
print(sockMerchant(n, ar))






def pageCount(n, p):
    # Turns from the front
    front_turns = p // 2
    
    # Turns from the back
    back_turns = n // 2 - p // 2
    
    # Return the minimum number of turns
    return min(front_turns, back_turns)

# Read input
n = int(input())  # total number of pages
p = int(input())  # target page number

# Call the function and print the result
print(pageCount(n, p))






def countingValleys(steps, path):
    altitude = 0
    valleys = 0

    for step in path:
        if step == 'U':
            altitude += 1
            # If we just came up to sea level from below, we finished a valley
            if altitude == 0:
                valleys += 1
        elif step == 'D':
            altitude -= 1

    return valleys

# Read input
steps = int(input())
path = input().strip()

# Call the function and print the result
print(countingValleys(steps, path))






def getMoneySpent(keyboards, drives, b):
    max_spent = -1
    
    for k in keyboards:
        for d in drives:
            total = k + d
            if total <= b and total > max_spent:
                max_spent = total
    
    return max_spent

# Read input
b, n, m = map(int, input().split())  # budget, number of keyboards, number of drives
keyboards = list(map(int, input().split()))
drives = list(map(int, input().split()))

# Call function and print the result
print(getMoneySpent(keyboards, drives, b))




def catAndMouse(x, y, z):
    distA = abs(x - z)
    distB = abs(y - z)
    
    if distA < distB:
        return "Cat A"
    elif distB < distA:
        return "Cat B"
    else:
        return "Mouse C"

# Read input
q = int(input())  # number of queries

for _ in range(q):
    x, y, z = map(int, input().split())
    print(catAndMouse(x, y, z))

