class Solution {
public:
    bool matchReplacement(string s, string sub, vector<vector<char>>& mappings) {
        int m = sub.size(), words = (m + 63) / 64;
        vector<uint64_t> place(128 * words);  // place[c * words + w]: where c stands in sub, as bits
        for (int j = 0; j < m; ++j)
            place[sub[j] * words + j / 64] |= 1ULL << j % 64;
        auto fits = place;  // fits: the places of sub where each letter is accepted
        for (auto& p : mappings)
            for (int w = 0; w < words; ++w)
                fits[p[1] * words + w] |= place[p[0] * words + w];

        vector<uint64_t> state(words);
        int used = 0;  // the words of state above this one are all zero
        for (char ch : s) {
            const uint64_t* fit = &fits[ch * words];
            used = min(used + 1, words);  // the shift can reach one more word
            uint64_t carry = 1;  // a new attempt starts at bit 0
            for (int w = 0; w < used; ++w) {
                uint64_t next = state[w] >> 63;
                state[w] = (state[w] << 1 | carry) & fit[w];  // bit j: the last j + 1 characters of s fit the first j + 1 of sub
                carry = next;
            }
            while (used && !state[used - 1])
                --used;
            if (state[(m - 1) / 64] >> (m - 1) % 64 & 1)
                return true;
        }
        return false;
    }
};
