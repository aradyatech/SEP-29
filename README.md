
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
            }
        }

        return ans;
    }
};

