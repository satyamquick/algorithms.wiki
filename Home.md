multimap<long long,int> q;
d[1]=0;par[1]=1;
q.insert(make_pair(0,1));
while(!q.empty())
{
long long dist=q.begin()->first,v=q.begin()->second;
q.erase(q.begin());
if(dist<=d[v])
{
tr(adj[v],it)
{
int cost=it->first,v2=it->second;
if(d[v2]>d[v]+cost)
{
d[v2]=d[v]+cost;
par[v2]=v;
q.insert(make_pair(d[v2],v2));
}
}
}
}//while
