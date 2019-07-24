Welcome to the privateToAngel wiki!
            for datainList in styleList.dataList: # 这里循环列表拿出来的是引用
                data = copy.deepcopy(datainList)  # 这里不能把引用放到列表，所以一定要深拷贝