
class Solution {
public:
    int minimumBuckets(string hamsters) {
        int n = hamsters.size();
        int ans = 0;

        for (int i = 0; i < n; i++) {
            if (hamsters[i] == 'H') {

                // Already has a bucket on the left
                if (i > 0 && hamsters[i - 1] == 'B')
                    continue;

                // Place bucket on the right
                if (i + 1 < n && hamsters[i + 1] == '.') {
                    hamsters[i + 1] = 'B';
                    ans++;
                }

                // Place bucket on the left
                else if (i > 0 && hamsters[i - 1] == '.') {
                    hamsters[i - 1] = 'B';
                    ans++;
                }

                // Impossible to feed this hamster
                else {
                    return -1;
                }
            }
        }

        return ans;
    }
};

class Solution {
public:
    int minimumAverageDifference(vector<int>& nums) {
        long long total = 0;
        
        for (int x : nums) {
            total += x;
        }

        long long prefix = 0;
        long long minDiff = LLONG_MAX;
        int ans = 0;
        int n = nums.size();

        for (int i = 0; i < n; i++) {
            prefix += nums[i];

            long long leftAvg = prefix / (i + 1);
            
            long long rightAvg = 0;
            if (i != n - 1) {
                rightAvg = (total - prefix) / (n - i - 1);
            }

            long long diff = abs(leftAvg - rightAvg);

            if (diff < minDiff) {
                minDiff = diff;
                ans = i;
            }
        }

        return ans;
    }
};



class Solution {
public:
    bool matchReplacement(string s, string sub, vector<vector<char>>& mappings) {
        bool mp[128][128] = {};

        for (auto &v : mappings)
            mp[v[0]][v[1]] = true;

        int n = s.size(), m = sub.size();

        for (int i = 0; i <= n - m; i++) {
            int j = 0;

            while (j < m) {
                if (sub[j] != s[i + j] &&
                    !mp[sub[j]][s[i + j]])
                    break;

                j++;
            }

            if (j == m)
                return true;
        }

        return false;
    }
};
class Solution {
public:
    vector<int> arrayChange(vector<int>& nums, vector<vector<int>>& operations) {
        unordered_map<int, int> mp;

        for (int i = 0; i < nums.size(); i++) {
            mp[nums[i]] = i;
        }

        for (auto &op : operations) {
            int oldVal = op[0];
            int newVal = op[1];

            int idx = mp[oldVal];

            nums[idx] = newVal;

            mp[newVal] = idx;
            mp.erase(oldVal);
        }

        return nums;
    }
};

class Solution {
public:
    bool canMakeSubsequence(string s, string t) {
        int m = s.size(), n = t.size();

        int i0 = 0, i1 = 0, j = 0;

        while (i1 < m && j < n) {

            if (s[i1] == t[j]) {
                i1++;
            }

            i1 = max(i1, i0 + 1);

            if (s[i0] == t[j]) {
                i0++;
            }

            j++;
        }

        return i1 == m;
    }
};
