# Split-Array-by-Prime-Indices
class Solution:
    def splitArray(self, nums: List[int]) -> int:
        n=len(nums)
        a=0
        b=0
        for i in range(n):
            if i<2:
                b+=nums[i]
                continue
            for j in range(2,int(i**0.5)+1):
                if i%j==0:
                   break
            else:
                a+=nums[i]
                continue
            b+=nums[i]
        return abs(a-b)
