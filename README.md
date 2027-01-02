class Solution {
public:
    string trafficSignal(int timer) {
        if (timer == 0) {
            return "Green";
        }
        else if (timer == 30) {
            return "Orange";
        }
        else if (timer > 30 && timer <= 90) {
            return "Red";
        }
        else {
            return "Invalid";
        }
    }
};
class Solution {
public:
    string kthDistinct(vector<string>& arr, int k) {
        unordered_map<string, int> freq;

        // Count frequency of each string
        for (string s : arr) {
            freq[s]++;
        }

        // Find the kth distinct string
        for (string s : arr) {
            if (freq[s] == 1) {
                k--;

                if (k == 0) {
                    return s;
                }
            }
        }

        return "";
    }
};
class Solution {
public:
    int secondHighest(string s) {
        int largest = -1;
        int second = -1;

        for (char c : s) {
            if (isdigit(c)) {
                int digit = c - '0';

                if (digit > largest) {
                    second = largest;
                    largest = digit;
                }
                else if (digit < largest && digit > second) {
                    second = digit;
                }
            }
        }

        return second;
    }
};
