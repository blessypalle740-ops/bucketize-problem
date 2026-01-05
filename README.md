# bucketize-problem
def bucketize(str):
    max_digit=-1
    max_index=0
    for i in range(len(str)):
        if int(str[i])>max_digit:
            max_digit=int(str[i])
            max_index=i
    return max_index
    
itemid=input().strip()
print(bucketize(itemid))
