Contains Duplicates 2
public:
    bool containsNearbyDuplicate(vector<int>& nums, int k) {
        unordered_map<int,int> mp;

        for(int i=0; i<nums.size(); i++) {
            if (mp.count(nums[i]) && i-mp[nums[i]]<=k)
                return true;
            mp[nums[i]]=i;
        }
        return false;
    }
};
Product of Array Except Self
public:
    vector<int> productExceptSelf(vector<int>& nums) {
        int n=nums.size(), prefix=1, suffix=1;
        vector<int> ans(n, 1);

        for (int i=0; i<n; i++) {
            ans[i]=prefix;
            prefix*=nums[i];
        }
        for (int i=n-1; i>=0; i--) {
            ans[i]*=suffix;
            suffix*=nums[i];
        }
        return ans;
    }
};
Median of two sorted array
public: 
    double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
        vector<int> final;
        int i=0, j=0;
    
        while(i<nums1.size() && j<nums2.size())
        {
            if(nums1[i]<nums2[j])
                final.push_back(nums1[i++]);
            else
                final.push_back(nums2[j++]);
        }
    
        while(i<nums1.size()) final.push_back(nums1[i++]);
        while(j<nums2.size()) final.push_back(nums2[j++]);
    
        int n=final.size();
        if(n%2==0)
            return (final[n/2-1]+final[n/2])/2.0;
        else
            return final[n/2];
    }
};
