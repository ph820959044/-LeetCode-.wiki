Welcome to the -LeetCode- wiki!
`    public boolean isUnicom(int[][] arr, int end, int temp, int n, ArrayList<Integer> list){
        if((arr[temp][end] == 1) || (arr[end][temp] == 1)){
            return true;
        }
        for (int j = 1; j < n+1; j++){
            if((arr[temp][j] == 1) || (arr[j][temp] == 1) && !list.contains(j)){
                list.add(j);
                temp = j;
                if(isUnicom(arr,end,temp,n,list)){
                    return true;
                }else{
                    return false;
                }
            }
        }
        return false;
    }`