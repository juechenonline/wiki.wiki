package exceljxl;

import java.io.BufferedWriter;
//读取Excel的类
import java.io.File;
import java.io.FileWriter;

import jxl.Cell;
import jxl.CellType;
import jxl.Sheet;
import jxl.Workbook;

public class TEST {
	
	public void GetList(String filePath,String i) {
        try {
            FileWriter fw = new FileWriter(filePath, true);
            BufferedWriter bw = new BufferedWriter(fw);
            bw.append(i+"\r\n");
            /*bw.write("abc\r\n ");// 往已有的文件上添加字符串
            bw.write("def\r\n ");
            bw.write("hijk ");*/
            bw.close();
            fw.close();
        } catch (Exception e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
    }	
////////////////////////////////////////////////////////////////
	public void GetFolderOne(String filePath,String i) {
        try {
            FileWriter fw = new FileWriter(filePath, true);
            BufferedWriter bw = new BufferedWriter(fw);
            
            	bw.append(i+"\r\n");
            
            
            /*bw.write("abc\r\n ");// 往已有的文件上添加字符串
            bw.write("def\r\n ");
            bw.write("hijk ");*/
            bw.close();
            fw.close();
        } catch (Exception e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
    }	
///////////////////////////////////////////////////////////////////
////////////////////////////////////////////////////////////////
public void GetFolderTwo(String filePath,String i) {
try {
FileWriter fw = new FileWriter(filePath, true);
BufferedWriter bw = new BufferedWriter(fw);

bw.append(i+"\r\n");


/*bw.write("abc\r\n ");// 往已有的文件上添加字符串
bw.write("def\r\n ");
bw.write("hijk ");*/
bw.close();
fw.close();
} catch (Exception e) {
// TODO Auto-generated catch block
e.printStackTrace();
}
}	
////////////////////////////////////////////////////////////////////////	
public void GetQuanXian(String filePath,String i) {
	try {
		FileWriter fw = new FileWriter(filePath, true);
		BufferedWriter bw = new BufferedWriter(fw);
		
		bw.append(i+"\r\n");
		
		bw.close();
		fw.close();
	} catch (Exception e) {
		e.printStackTrace();
		}
	}	
//////////////////////////////////////////////////////////////////////
//获取用户工号,并分组
public void GetUserID(String filePath,String write,String read) {
	try {
		FileWriter fw = new FileWriter(filePath, true);
		BufferedWriter bw = new BufferedWriter(fw);

		bw.append(write +"\r\n" +read +"\r\n");//在生成的txt文本中,奇数行为写,偶数行为读
		bw.flush();

		bw.close();
		fw.close();
	} catch (Exception e) {
		e.printStackTrace();
		}
	}	
///////////////////////////////////////////////////////////////////



	
public static void main(String args[]) {
    try {
    	TEST txt = new TEST();
    	
    	//每次运行都生成新的文件
    	String []pf = new String[]{"1107.txt","1108.txt","1109.txt","1110.txt","1111.txt"}; 
    	for(int i=0;i<pf.length;i++){
    		File newFile =new File(pf[i]);
            if(newFile.exists())
            {       
            	newFile.delete();
                System.out.println(pf[i] + " 已删除！！！");
            }
    	}
    	
    	
    	
    	
    	
    	
    	
    	
    	
        Workbook book = Workbook.getWorkbook(new File("test11012.xls"));
        // 获得第一个工作表对象
        Sheet sheet = book.getSheet(0);
        
        int columnum = sheet.getColumns();// 得到列数
        int rownum = sheet.getRows();// 得到行数
        String []lsz = new String[rownum];
        String []fosz = new String[rownum];
        String []ftsz = new String[rownum];
        String []qxsz = new String[rownum];
        int []flagL = new int[rownum];//记录文件库的下标
        int []flagFO = new int[rownum];//记录一级文件夹的下标
        int []flagFT = new int[rownum];//记录二级文件夹的下标
        int []flagQX = new int[rownum];//记录权限的下标
        
        System.out.println("列数 = " + columnum);
        System.out.println("行数 = " + rownum);
        // 得到第一列第一行的单元格
        
        
/////////////获取文件库数组:一维/////////////////////////////////////////        
        int sum1=0; 
        for(int i=0;i<rownum;i++){
        	Cell cell1 = sheet.getCell(0, i);
        	String result = cell1.getContents();
        	lsz[i]=result;
        	if(cell1.getType() != CellType.EMPTY){
        		//JXL判断单元格为空的方法
        		//cell1.getType() != CellType.EMPTY
        		//result != null && !"".equals(result)
        		
        		flagL[sum1]=i;
                
                //System.out.println("flagL= "+i);
                sum1=sum1+1;
        	}
        }
        System.out.println("sum1= "+sum1);
        for(int i=0;i<lsz.length;i++){
        	if(lsz[i] != null && !"".equals(lsz[i])){
        		String j=lsz[i];
            	txt.GetList("F:\\eclipsepy821\\exceljxl\\1107.txt",j);
        	}
        }        
/////////////获取一级文件夹数组://///////////////////////////////////////        
    int sum2=0;  
    for(int i=0;i<rownum;i++){
    	Cell cell1 = sheet.getCell(1, i);
    	String result = cell1.getContents();
    	fosz[i]=result;
    	System.out.println("165= "+fosz[i]);
    	if(cell1.getType() != CellType.EMPTY){
            flagFO[sum2]=i;//记录一级文件夹的下标
            sum2=sum2+1;
    	}
    }
    System.out.println("sum2= "+sum2);
    for(int i=0;i<sum1;){
    	int Q=i;
    	String m="";//每次存放一个文件库的一级文件夹的字符串:m=“F1,F2,F3”
    	for(int j=0;j<sum2;){
    		if(flagFO[j]<flagL[Q]){
    			String k=fosz[flagFO[j]];
				if("".equals(m)){//为了获得特定格式:F1,F2,F3
					m=k;
				}else{
					m=m+","+k;
				}	
				j++;
    		}else if(flagFO[j]>flagL[Q] && Q<sum1){//Q为文件库数组下标,不能越界
				Q=Q+1;
				j=j+0;
				if(!"".equals(m)){//为了获得特定格式:F1,F2,F3
					txt.GetFolderOne("F:\\eclipsepy821\\exceljxl\\1108.txt",m);
				}
				
		    	m="";//获取完一个文件库的一级文件夹后,重置为空，以便存放下一个文件库的文件夹
			}else{
				//获取最后一个文件库的一级文件夹
				String k=fosz[flagFO[j]];
				if("".equals(m)){
					m=k;
				}else{
					m=m+","+k;
				}	
				j++;
			}
    	}
    	//获取最后一个文件库的一级文件夹
    	txt.GetFolderOne("F:\\eclipsepy821\\exceljxl\\1108.txt",m);
    	m="";
    	i=Q;//终止外层循环
    }    
 
/////////////获取二级文件夹数组://///////////////////////////////////////        
int sum3=0;  
for(int i=0;i<rownum;i++){
	Cell cell1 = sheet.getCell(2, i);
	String result = cell1.getContents();
	ftsz[i]=result;
	System.out.println("ftwo= "+ftsz[i]);
	if(cell1.getType() != CellType.EMPTY){
		flagFT[sum3]=i;//记录二级文件夹的下标
		System.out.println("flagFT= "+i);
		sum3=sum3+1;
	}
}
System.out.println("sum3= "+sum3);
for(int i=0;i<sum1;){
	int Q=i;
	String m="";//每次存放一个文件库的二级文件夹的字符串:m=“F1,F2,F3”
	for(int fo=0;fo<sum2;){
		for(int j=0;j<sum3;){
			if(flagFT[j]<flagL[Q]){//判断二级文件夹是否在当前文件库
				if(flagFT[j]<flagFO[fo] && flagFT[j]>flagFO[fo-1] ){
					String k=ftsz[flagFT[j]];
					System.out.println("k5= "+k);
					System.out.println("j5= "+j);
					if("".equals(m)){//为了获得特定格式:F1,F2,F3
						m=k;
					}else{
						m=m+","+k;
					}	
				}else{
					String k=ftsz[flagFT[j]];
					System.out.println("k4= "+k);
					System.out.println("j4= "+j);
					if("".equals(m)){//为了获得特定格式:F1,F2,F3
						m=k;
					}else{
					m=m+";"+k;
					}
					fo=fo+1;
				}
				j++;
			}else if(flagFT[j]>flagL[Q] && Q<sum1){//Q为文件库数组下标,不能越界
				Q=Q+1;
				j=j+0;
				fo=fo+1;
				if(!"".equals(m)){//为了获得特定格式:F1,F2,F3
					txt.GetFolderOne("F:\\eclipsepy821\\exceljxl\\1109.txt",m);
				}
				m="";//获取完一个文件库的一级文件夹后,重置为空，以便存放下一个文件库的文件夹
				System.out.println("j3= "+j);
				System.out.println("Q3= "+Q);
			}else{
			//获取最后一个文件库的二级文件夹
			String k=ftsz[flagFT[j]];
			System.out.println("k6= "+k);
			System.out.println("j6= "+j);
			if("".equals(m)){
				m=k;
			}else{
				m=m+","+k;
			}	
			j++;
			fo=fo+1;
		}
	}
	//获取最后一个文件库的一级文件夹
	txt.GetFolderTwo("F:\\eclipsepy821\\exceljxl\\1109.txt",m);
	m="";
	i=Q;//终止外层循环
	}
}

/*
///////////////////////////////////////////////////////////////////////////// 
//获取权限群组
int sum4=0;  
for(int i=0;i<rownum;i++){
	Cell cell1 = sheet.getCell(3, i);
	String result = cell1.getContents();
	qxsz[i]=result;
	System.out.println("165= "+qxsz[i]);
	if(cell1.getType() != CellType.EMPTY){
		flagQX[sum4]=i;//记录权限的下标
		System.out.println("flagQX= "+i);
		sum4=sum4+1;
		txt.GetQuanXian("F:\\eclipsepy821\\exceljxl\\1110.txt",result);
	}
}
////////////////////////////////////////////////////////////////////////// 
//获取权限群组对应的用户
String wUserID = "";//存放每一行的所有写权限的用户ID
String rUserID = "";//存放每一行的所有读权限的用户ID

for(int i=0;i<sum4;i++){
	for(int j=5;j<columnum;j++){
		
		Cell cell1 = sheet.getCell(j,flagQX[i]);//获取用户权限
		String result = cell1.getContents();
		
		Cell cell2 = sheet.getCell(j,0);//获取用户的工号
		String result2 = cell2.getContents();
		
		if(cell1.getType() != CellType.EMPTY){//判断权限是否存在
			if("●".equals(result)){
				if("".equals(wUserID)){
					wUserID = result2;
				}else{
					wUserID = wUserID+","+result2;
				}	
			}else{
				if("".equals(rUserID)){
					rUserID = result2;;
				}else{
					rUserID = rUserID+","+result2;
				}	
			}
		}
	}
	
	System.out.println("● = Write = "+ wUserID);
	System.out.println("○ = Read = "+ rUserID);
	txt.GetUserID("F:\\eclipsepy821\\exceljxl\\1111.txt",wUserID,rUserID);
	wUserID="";//获取完一行用户权限后，重置为""
	rUserID="";
}
////////////////////////////////////////////////////////////////////////       
        */
        book.close();
    } catch (Exception e) {
        System.out.println(e);
    }
  }
}

