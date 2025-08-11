def FizzBuzz(num):
   result = []
   mine = 1
   num = int(num)
   while mine <= num:
        if mine % 3 == 0 and mine % 5 == 0:
            result.append("FizzBuzz")
        elif mine % 3 == 0:
            result.append("Fizz")
        elif mine % 5 == 0:
            result.append("Buzz")
        else:
            result.append(str(mine))
        mine += 1

   return ' '.join(result)  # Print the FizzBuzz output
   #return num  # Return num as you requested

# keep this function call here 
print(FizzBuzz(input()))
