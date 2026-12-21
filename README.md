<img width="959" height="431" alt="image" src="https://github.com/user-attachments/assets/900f9c2f-cc3a-4bf6-872f-2249ab011c14" />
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

class Solution {
public:
    long long maxProduct(vector<int>& nums) {
        int n = nums.size();
        sort(nums.begin(), nums.end());

        long long ans = 0;

        // Maximum product using one replaced element
        long long a = abs((long long)nums[0]);
        long long b = abs((long long)nums[n - 1]);

        // Find two largest absolute values
        vector<long long> v;
        for (int x : nums) {
            v.push_back(abs((long long)x));
        }

        sort(v.begin(), v.end());

        ans = 1LL * 100000 * v[n - 1] * v[n - 2];

        // If n >= 4, we can preserve three original elements
        if (n >= 4) {
            long long p1 = 1LL * nums[n - 1] * nums[n - 2] * nums[n - 3];
            long long p2 = 1LL * nums[0] * nums[1] * nums[n - 1];

            ans = max(ans, max(p1, p2));
        }

        return ans;
    }
};
class Solution {
public:
    string replaceDigits(string s) {
        for (int i = 1; i < s.size(); i += 2) {
            s[i] = s[i - 1] + (s[i] - '0');
        }
        return s;
    }
};

            j++;
        }

        return i1 == m;
    }
};
!
class Solution {
public:
    int countPyramids(vector<vector<int>>& grid) {
        int m = grid.size();
        int n = grid[0].size();

        vector<vector<int>> dp(m, vector<int>(n, 0));
        int ans = 0;

        // Downward pyramids
        for (int i = m - 1; i >= 0; i--) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 1) {
                    dp[i][j] = 1;

                    if (i + 1 < m && j > 0 && j + 1 < n) {
                        dp[i][j] += min({
                            dp[i + 1][j - 1],
                            dp[i + 1][j],
                            dp[i + 1][j + 1]
                        });
                    }

                    ans += dp[i][j] - 1;
                }
            }
        }

        // Reset DP
        for (auto &row : dp)
            fill(row.begin(), row.end(), 0);

        // Inverse (upward) pyramids
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 1) {
                    dp[i][j] = 1;

                    if (i > 0 && j > 0 && j + 1 < n) {
                        dp[i][j] += min({
                            dp[i - 1][j - 1],
                            dp[i - 1][j],
                            dp[i - 1][j + 1]
                        });
                    }

                    ans += dp[i][j] - 1;
                }
            }
        }

        return ans;
    }
};

class Solution {
public:
    vector<vector<int>> findFarmland(vector<vector<int>>& land) {
        int m = land.size();
        int n = land[0].size();

        vector<vector<int>> ans;

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {

                if (land[i][j] == 1 &&
                    (i == 0 || land[i-1][j] == 0) &&
                    (j == 0 || land[i][j-1] == 0)) {

                    int r = i, c = j;

                    while (r + 1 < m && land[r+1][j] == 1)
                        r++;

                    while (c + 1 < n && land[i][c+1] == 1)
                        c++;

                    ans.push_back({i, j, r, c});
                }

                
class Solution {
public:
    int longestArithmetic(vector<int>& nums) {
        int n = nums.size();

        vector<int> l(n, 2), r(n, 2);

        l[0] = 1;
        r[n - 1] = 1;

        // Longest arithmetic subarray ending at i
        for (int i = 2; i < n; i++) {
            if (nums[i] - nums[i - 1] ==
                nums[i - 1] - nums[i - 2]) {
                l[i] = l[i - 1] + 1;
            }
        }

        // Longest arithmetic subarray starting at i
        for (int i = n - 3; i >= 0; i--) {
            if (nums[i + 1] - nums[i] ==
                nums[i + 2] - nums[i + 1]) {
                r[i] = r[i + 1] + 1;
            }
        }

        int ans = max(l[n - 2], r[1]) + 1;

        // Try changing each middle element
        for (int i = 1; i < n - 1; i++) {
            int diff = nums[i + 1] - nums[i - 1];

            int curr = max(l[i - 1], r[i + 1]) + 1;

            if (diff % 2 == 0) {
                diff /= 2;

                int left = 1, right = 1;

                if (i > 1 &&
                    nums[i - 1] - nums[i - 2] == diff) {
                    left = l[i - 1];
                }

                if (i + 2 < n &&
                    nums[i + 2] - nums[i + 1] == diff) {
                    right = r[i + 1];
                }

                curr = max(curr, left + right + 1);
            }

            ans = max(ans, curr);
        }

        return ans;
    }
};


class Solution {
public:
    long long minimumCost(vector<int>& nums, vector<int>& cost, int k) {
        int n = nums.size();

        vector<long long> s(n + 1, 0), c(n + 1, 0);

        for (int i = 0; i < n; i++) {
            s[i + 1] = s[i] + nums[i];
            c[i + 1] = c[i] + cost[i];
        }

        vector<long long> dp(n + 1, LLONG_MAX);
        dp[0] = 0;

        for (int i = 1; i <= n; i++) {
            for (int j = 0; j < i; j++) {
                long long curr = dp[j]
                    + s[i] * (c[i] - c[j])
                    + 1LL * k * (c[n] - c[j]);

                dp[i] = min(dp[i], curr);
            }
        }

        return dp[n];
    }
};
            }
        }

        return ans;
    }
};

class Solution {
public:
    bool isPrefixString(string s, vector<string>& words) {
        string ans = "";

        for (int i = 0; i < words.size(); i++) {
            ans += words[i];

            if (ans == s) {
                return true;
            }

            if (ans.size() > s.size()) {
                return false;
            }
        }

        return false;
    }
};
103

class Solution {
public:
    unordered_set<string> vis;

    bool dfs(string &s1, string &s2, int i, int j, int diff) {
        if (i == s1.size() && j == s2.size())
            return diff == 0;

        string key = to_string(i) + "," + to_string(j) + "," + to_string(diff);

        if (vis.count(key)) return false;
        vis.insert(key);

        // Process numbers in s1
        int num = 0;
        for (int k = i; k < s1.size() && k < i + 3; k++) {
            if (!isdigit(s1[k])) break;

            num = num * 10 + (s1[k] - '0');

            if (dfs(s1, s2, k + 1, j, diff + num))
                return true;
        }

        // Process numbers in s2
        num = 0;
        for (int k = j; k < s2.size() && k < j + 3; k++) {
            if (!isdigit(s2[k])) break;

            num = num * 10 + (s2[k] - '0');

            if (dfs(s1, s2, i, k + 1, diff - num))
                return true;
        }

        // Match extra characters
        if (diff > 0 && j < s2.size() && isalpha(s2[j])) {
            if (dfs(s1, s2, i, j + 1, diff - 1))
                return true;
        }

        if (diff < 0 && i < s1.size() && isalpha(s1[i])) {
            if (dfs(s1, s2, i + 1, j, diff + 1))
                return true;
        }

        // Match equal letters
        if (diff == 0 && i < s1.size() && j < s2.size() &&
            isalpha(s1[i]) && isalpha(s2[j]) && s1[i] == s2[j]) {
            if (dfs(s1, s2, i + 1, j + 1, 0))
                return true;
        }

        return false;
    }

    bool possiblyEquals(string s1, string s2) {
        vis.clear();
        return dfs(s1, s2, 0, 0, 0);
    }
};

