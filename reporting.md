import numpy as np
import pandas as pd
import re
from scipy.signal import savgol_filter
import matplotlib.pyplot as plt
import shutil
from scipy import sparse
from scipy.sparse.linalg import spsolve
from sklearn.metrics import auc
from scipy.signal import find_peaks


start_time = time.time()

#Root Directory Selection
path = r'\\10.138.112.118\Analsis results\개인폴더\MSY\XPS\0608_202430,3551,4456,6342,6399\Experiment\Charge Compensation\204456'

os.chdir(path)

sum_df = pd.DataFrame(columns=['SN','Sample','Scan'])
cc_df = pd.DataFrame(columns=['SN','SPL','CC'])
tot_list = glob.glob('%s\\**'%path, recursive=True)

cln_list = [x for x in tot_list if 'xlsx' in x]

for file in cln_list:
    os.remove(file)
    
tot_list = [x for x in tot_list if 'avg' in x and 'Depth' not in x and 'Survey' not in x]


#### Create Summary df
for i in range(len(tot_list)):        
    if 'Ion Beam Etch' in tot_list[i]:
        sn = tot_list[i].split('\\')[-4]
        spl = tot_list[i].split('\\')[-3]
        scn = tot_list[i].split('\\')[-1].split(' ')[0]
    else:
        sn = tot_list[i].split('\\')[-3]
        spl = tot_list[i].split('\\')[-2]
        scn = tot_list[i].split('\\')[-1].split(' ')[0]
        
    d = {'SN':sn, 'Sample':spl, 'Scan':scn}    
    info = pd.DataFrame([d])    
    sum_df = sum_df.append(info)

sum_df = sum_df.reset_index(drop=True)
sn_list = sum_df['SN'].unique()

# RSF Library
#rsf_file = r'C:\Users\PU000351\Desktop\XPS 자동화\Peak.xlsx'
# rsf_file = r'\\192.0.0.1\c\DATA\XPS 자동화\Peak.xlsx'
# rsf_df = pd.read_excel(rsf_file)

for file in tot_list:
    try:
        f = open(file, 'r', encoding='UTF-16')
        data = f.readlines()
    except UnicodeError:
        f = open(file, 'r', encoding='UTF-8')
        data = f.readlines()
    
    if 'Ion Beam Etch' not in file:
        sn = file.split('\\')[-3]
        spl = file.split('\\')[-2]
        scn = file.split('\\')[-1].split(' ')[0]
    else:
        sn = file.split('\\')[-4]
        spl = file.split('\\')[-3]
        scn = file.split('\\')[-1].split(' ')[0]
        
    for i in range(len(data)):
        if data[i] == '$SPACEAXES=1\n':
            spaceaxis=data[i+1].split(',')[0:3]            
            ev = float(spaceaxis[0].split(' ')[-1])    
            step = float(spaceaxis[1])
            points = int(spaceaxis[2])
    
            x = 1486.6 - np.linspace(ev, ev + step*points, points)
            x = [round(x,1) for x in x]
        if data[i] == '$DATA=*\n':
            ydata = data[i+1:]
        
    f.close()
        
    y = []
    
    for i in range(len(ydata)):        
        ydata1 = re.findall("\d+\.\d+",ydata[i])
        
        for j in range(len(ydata1)):
            y.append(round(float(ydata1[j]),3))
            
    data = pd.DataFrame({'Binding Energy':x, 'Counts':y})    
    
    x = data['Binding Energy']
    y = data['Counts']   
    
    if 'Ru3d' in scn:
        My, my = max(y), min(y)
        ynorm = (y-my)/(My-my)
        ynorm_f = savgol_filter(ynorm, 9, 3) # window size 51, polynomial order 3
        peaks, _ = find_peaks(ynorm_f, 0.8)
        cc = 280.2 - x[peaks].iloc[0]
        cc_info =  pd.DataFrame({"SN":[sn],'SPL':[spl],'CC':[cc]}) 
        cc_df = cc_df.append(cc_info)        
    
    elif 'C1s' in scn:
        My, my = max(y), min(y)
        ynorm = (y-my)/(My-my)
        ynorm_f = savgol_filter(ynorm, 9, 3) # window size 51, polynomial order 3
        peaks, _ = find_peaks(ynorm_f, 0.8)
        cc = 284.8 - x[peaks].iloc[0]
        cc_info =  pd.DataFrame({"SN":[sn],'SPL':[spl],'CC':[cc]}) 
        cc_df = cc_df.append(cc_info)
        #plt.plot(x,ynorm_f)
        #plt.plot(x[peaks], ynorm_f[peaks], "x")
        #plt.show()               
        
    filepath = file[:-4]+'_%s_%s.xlsx'%(sn,spl)
   
    with pd.ExcelWriter(filepath) as writer:
        data.to_excel(writer, sheet_name='%s'%scn, index=False)


xlsx_list = glob.glob('%s\\**\\*.xlsx'%path, recursive=True)
xlsx_list = [x for x in xlsx_list if 'Scan' in x]

if os.path.isdir('Results'):
    shutil.rmtree('Results')
    
if not os.path.isdir('Results'):
    os.mkdir('Results')

for SN in sn_list:
    
    sndf = sum_df.copy()
    ccdf = cc_df.copy()    
    sndf = sndf[sndf.loc[:,'SN']==SN]
    ccdf = ccdf[ccdf.loc[:,'SN']==SN]        
    scn_list = sndf['Scan'].unique()
    with pd.ExcelWriter('results\\%s.xlsx'%SN) as writer:            
        for SCN in scn_list:
            condf = pd.DataFrame()
            for file in xlsx_list:
                
                df = pd.read_excel(file)       
                
                
                sn = file.split('_')[-2]
                spl = file.split('_')[-1].split('.')[0]
                scn = file.split('_')[-3].split('\\')[-1].split(' ')[0]                
                
                x = df['Binding Energy']            
                y = df['Counts']
                
                ccdf1 = ccdf.copy()
                
                if sn==SN and scn==SCN:                
                    cc = ccdf1[ccdf1.loc[:,'SPL']==spl].iloc[0,2]                
                    x = x+cc
                    plt.plot(x,y,linewidth=0.5, label=spl)
                    #df['Counts'] = df['Counts'] + cc
                    df['Binding Energy'] = df['Binding Energy'] + cc
                    df = df.rename(columns={'Binding Energy' : spl+' Binding Energy', 'Counts' : spl+' Counts'})
                    condf = pd.concat([condf, df],axis=1)                    
            
            plt.gca().invert_xaxis()                
            plt.legend(loc='upper right')            
            plt.xlabel('Binding Energy (eV)', fontweight='bold')
            plt.ylabel('Counts (/s)', fontweight='bold')
            plt.savefig('%s_%s.png'%(SN,SCN), dpi=300, bbox_inches='tight')            
            plt.close()
            
            condf.to_excel(writer, sheet_name = '%s'%SCN, index = False)                    
            workbook = writer.book
            worksheet = writer.sheets[SCN]            
            worksheet.insert_image(10, 10, '%s_%s.png'%(SN, SCN))
            
        
print('결과정리 완료')
print('소요시간 : %.1f 초' % (time.time() - start_time))
