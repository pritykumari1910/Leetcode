class Solution {
public:
    int minDeletion(string s, int k) {
        array<int, 26> counts{};
        for (char c : s)
            counts[c - 'a']++;

        ranges::sort(counts, greater());
        return accumulate(counts.begin() + k, counts.end(), 0);
    }
};
