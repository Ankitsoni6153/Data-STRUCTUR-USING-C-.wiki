
#include <cmath>
#include <cstdio>
#include <vector>
#include <iostream>
#include <algorithm>
#include <list>
#include <queue>
using namespace std;

class Graph {
    public:
        Graph(int n) {
            data.resize(n);
        }
    
        void add_edge(int u, int v) {
            data[u].push_back(v);
            data[v].push_back(u);
        }
    
        vector<int> shortest_reach(int start) {
            vector<int> result(data.size(), -1);
            std::queue<int> q;
            q.push(start);
            result[start] = 0;
            while(!q.empty())
            {
                int v = q.front();
                q.pop();
                for(auto it = data[v].begin(); it != data[v].end(); it++)
                {
                    if (result[*it] < 0)
                    {
                        result[*it] = result[v]+6;
                        q.push(*it);
                    }
                }
            }
         
            return result;
        }
    
    private:
        std::vector<std::list<int> > data;
};

int main() {
    int queries;
    cin >> queries;
        
    for (int t = 0; t < queries; t++) {
      
      int n, m;
        cin >> n;
      
        Graph graph(n);
        cin >> m;
       
        for (int i = 0; i < m; i++) {
            int u, v;
            cin >> u >> v;
            u--, v--;
          
            graph.add_edge(u, v);
        }
      int startId;
        cin >> startId;
        startId--;
       
        vector<int> distances = graph.shortest_reach(startId);

        for (int i = 0; i < distances.size(); i++) {
            if (i != startId) {
                cout << distances[i] << " ";
            }
        }
        cout << endl;
    }
    
    return 0;
}
            //Ankit Soni
            //happy
