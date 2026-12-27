class Solution {
public:
    std::string trafficSignal(int timer) {
        std::vector<std::string> dp(1001);

        dp[0] = "Green";
        dp[1] = "Invalid";
        dp[30] = "Orange";
        dp[31] = "Red";
        dp[91] = "Invalid";

        for (int c = 1; c <= timer; c++) {
            if (!dp[c].empty()) continue;
            // Groundbreaking transition
            dp[c] = dp[c - 1];
        }
        return dp[timer];
    }
};
