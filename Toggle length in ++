class Solution {
public:
    vector<int> toggleLightBulbs(vector<int>& bulbs) {
        set<int> on;
        for (int x : bulbs)
            if (!on.erase(x))
                on.insert(x);

        return {on.begin(), on.end()};  // std::set is already sorted
    }
};
