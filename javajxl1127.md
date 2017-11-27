package exceljxl;



import java.io.BufferedWriter;

//读取Excel的类

import java.io.File;

import java.io.FileWriter;

import java.util.ArrayList;

import java.util.List;



import jxl.Cell;

import jxl.CellType;

import jxl.Sheet;

import jxl.Workbook;



public class TEST {



	////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

	public void GetWebInfo(String filePath, String i) {

		try {

			FileWriter fw = new FileWriter(filePath, true);

			BufferedWriter bw = new BufferedWriter(fw);

			bw.append(i + "\r\n");

			bw.flush();

			bw.close();

			fw.close();

		} catch (Exception e) {

			e.printStackTrace();

		}

	}


	//////////////////////////////////////////////////////////////////////

	// 获取用户工号,并分组

	public void GetUserID(String filePath, String write, String read) {

		try {

			FileWriter fw = new FileWriter(filePath, true);

			BufferedWriter bw = new BufferedWriter(fw);

			bw.append(write + "\r\n" + read + "\r\n");// 在生成的txt文本中,奇数行为写,偶数行为读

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



			// 每次运行都生成新的文件

			String[] pf = new String[] { "Doc_Base.txt", "FolderOne.txt", "FolderTwo.txt", "Groups_AD.txt",

					"User_name.txt" };

			for (int i = 0; i < pf.length; i++) {

				File newFile = new File(pf[i]);

				if (newFile.exists()) {

					newFile.delete();

					System.out.println(pf[i] + " 已删除！！！");

				}

			}



			Workbook book = Workbook.getWorkbook(new File("test11021.xls"));

			// 获得第一个工作表对象

			Sheet sheet = book.getSheet(0);



			int columnum = sheet.getColumns();// 得到列数

			int rownum = sheet.getRows();// 得到行数

			String[] lsz = new String[rownum];

			String[] fosz = new String[rownum];

			String[] ftsz = new String[rownum];

			String[] qxsz = new String[rownum];

			int[] flagL = new int[rownum];// 记录文件库的下标

			int[] flagFO = new int[rownum];// 记录一级文件夹的下标

			int[] flagFT = new int[rownum];// 记录二级文件夹的下标

			int[] flagQX = new int[rownum];// 记录权限的下标

			int[] flagNullO = new int[rownum];// 记录没有一级文件夹的文件库的下标

			System.out.println("列数 = " + columnum);

			System.out.println("行数 = " + rownum);

			// 得到第一列第一行的单元格



			///////////// 获取文件库数组:一维/////////////////////////////////////////

			int sum1 = 0;

			for (int i = 0; i < rownum; i++) {

				Cell cell1 = sheet.getCell(0, i);

				String result = cell1.getContents();

				lsz[i] = result;

				if (cell1.getType() != CellType.EMPTY) {

					// JXL判断单元格为空的方法

					// cell1.getType() != CellType.EMPTY

					// result != null && !"".equals(result)

					flagL[sum1] = i;

					sum1 = sum1 + 1;

				}

				// 由于自动生成的int数组,若为空时,会自动填充0,因此有时判断遇到0时,出现异常,故用行数填充。

				flagL[i] = rownum * 2;

			}



			for (int i = 0; i < flagL.length; i++) {

				// 测试文件库下标数组

				System.out.println("164flagL[" + i + "]= " + flagL[i]);

			}



			System.out.println("sum1= " + sum1);



			for (int i = 0; i < lsz.length; i++) {

				// 测试文件库数组

				System.out.println("lsz[" + i + "]= " + lsz[i]);

			}



			for (int i = 0; i < lsz.length; i++) {

				if (lsz[i] != null && !"".equals(lsz[i])) {

					// 输出文件库列表

					txt.GetWebInfo("F:\\eclipsepy821\\exceljxl\\Doc_Base.txt", lsz[i]);

				}

			}



			///////////////////////////////////////////////////////////////////////////////////////////////

			// 判断是否有一级文件夹

			if (sum1 != 1) {

				int sumL = 0;

				for (int i = 0; i < sum1; i++) {

					if (i < rownum - 2) {

						Cell cell11 = sheet.getCell(1, flagL[i] + 1); // 获取非最后一个文件库下一行对应的一级文件夹的内容

						if (flagL[i + 1] - flagL[i] == 1 || cell11.getType() == CellType.EMPTY) {// 判断非最后一个文件库是否有一级文件夹

							flagNullO[sumL] = flagL[i];// 记录文件库下标

							sumL = sumL + 1;

						}

					} else if (flagL[i] == rownum - 1) {// 如果最后一个文件库没有一级文件夹

						flagNullO[sumL] = flagL[i];// 记录文件库下标

						sumL = sumL + 1;

					}



				}

				System.out.println("sumL= " + sumL);

			} else {// 只有一个文件库

				Cell cell11 = sheet.getCell(1, flagL[sum1 - 1] + 1); // 获取第一个一级文件夹

				if (cell11.getType() == CellType.EMPTY) {// 如为空,则无二级;否则继续判断。

					flagNullO[sum1 - 1] = flagL[sum1 - 1];// 记录文件库下标

				}

			}

			for (int i = 0; i < flagNullO.length; i++) {

				if (flagNullO[i] == 0) {

					// 由于自动生成的int数组,若为空时,会自动填充0,因此有时判断遇到0时,出现异常,故用行数填充。

					flagNullO[i] = rownum * 3;

				}

			}



			for (int i = 0; i < flagNullO.length; i++) {

				System.out.println("flagNullO[" + i + "] =" + flagNullO[i]);

			}



			///////////// 获取一级文件夹数组://///////////////////////////////////////

			int sum2 = 0;

			int kkk = 0;

			for (int i = 0; i < rownum; i++) {

				Cell cell1 = sheet.getCell(1, i);

				String result = cell1.getContents();

				fosz[i] = result;

				System.out.println("kkk= " + " = " + kkk);

				if (i == flagNullO[kkk]) {

					flagFO[sum2] = i;// 记录一级文件夹的下标

					fosz[i] = "null";

					kkk = kkk + 1;

					System.out.println("flagFO[" + sum2 + "]= " + flagFO[sum2] + "===i===" + i);

					sum2 = sum2 + 1;

				} else if (cell1.getType() != CellType.EMPTY) {

					flagFO[sum2] = i;// 记录一级文件夹的下标

					sum2 = sum2 + 1;

					System.out.println("flagFO[" + sum2 + "]= " + flagFO[sum2] + "===sum2===" + sum2);

				}

			}

			for (int i = 0; i < rownum; i++) {

				// 由于自动生成的int数组,若为空时,会自动填充0,因此有时判断遇到0时,出现异常,故用行数填充。

				if (flagFO[i] == 0) {

					flagFO[i] = rownum * 4;

				}

			}



			for (int i = 0; i < fosz.length; i++) {

				// 测试一级文件夹

				System.out.println("fosz[" + i + "]= " + fosz[i]);

			}



			for (int i = 0; i < flagFO.length; i++) {

				// 测试一级文件夹下标



				System.out.println("flagFO[" + i + "]= " + flagFO[i]);

			}



			/////////////////////////////////////////////////////////////////////////////////////

			System.out.println("sum2= " + sum2);

			for (int i = 0; i < sum1;) {

				int Q = i;

				String m = "";// 每次存放一个文件库的一级文件夹的字符串:m=“F1,F2,F3”

				System.out.println("FFFFFFFFFFFFF = ");

				for (int j = 0; j < sum2;) {

					System.out.println("HHHHHHHHHHHHH = " + fosz[flagFO[j]]);

					System.out.println(flagFO[j] + "=llllllllllllllllllll = " + flagL[Q]);

					System.out.println("rrrrrrrrrrrrrrrrrrrrrr = " + lsz[flagL[Q]]);

					if (flagFO[j] == flagL[Q] && Q < sum1) {

						m = "";

						System.out.println("2222222222233333333333333355555555555 = " + fosz[flagFO[j]]);

						txt.GetWebInfo("F:\\eclipsepy821\\exceljxl\\FolderOne.txt", fosz[flagFO[j]]);

						j++;

						Q++;

					} else {

						if (flagFO[j] > flagL[Q] && flagFO[j] < flagL[Q + 1] && Q + 1 < sum1) {// L1<F11<L2

							String k = fosz[flagFO[j]];

							if (flagFO[j + 1] < flagL[Q + 1]) {

								if ("".equals(m)) {// 为了获得特定格式:F1,F2,F3

									m = k;

								} else {

									m = m + "," + k;

								}

								j++;

							} else if (flagFO[j + 1] >= flagL[Q + 1] && !"".equals(m)) {

								m = m + "," + k;

								txt.GetWebInfo("F:\\eclipsepy821\\exceljxl\\FolderOne.txt", m);

								m = "";

								j++;

								Q++;

							} else {

								txt.GetWebInfo("F:\\eclipsepy821\\exceljxl\\FolderOne.txt", k);

								j++;

								Q++;

							}

						} else if (flagFO[j] > flagL[sum1 - 1]) {// F11>L2 最后一个L

							String k = fosz[flagFO[j]];

							if ("".equals(m)) {// 为了获得特定格式:F1,F2,F3

								m = k;

							} else {

								m = m + "," + k;

							}

							j++;

							System.out.println("285当前文件夹大于文件库!!!=" + j + "===" + m);

						} else {// F11<L1

								// System.out.println("当前文件夹小于文件库!!!");

							j++;

						}

					}

					// 由于自动生成的int数组,若为空时,会自动填充0,因此有时判断遇到0时,出现异常,故用行数填充。

					// j++;

				}

				if (!"".equals(m)) {

					txt.GetWebInfo("F:\\eclipsepy821\\exceljxl\\FolderOne.txt", m);

				}

				System.out.println("当前文件夹小于文件库!!!");

				m = "";

				i = Q + 1;

			}



			///////////////////////// 获取二级文件夹数组://///////////////////////////////////////

			int sum3 = 0;

			System.out.println("11111111111111111111111= ");



			for (int i = 0; i < rownum; i++) {

				Cell cell1 = sheet.getCell(2, i);

				String result = cell1.getContents();

				ftsz[i] = result;

			}

			System.out.println("22222222222222222222222222222222222222222222222222222= ");

			for (int i = 0; i < ftsz.length; i++) {

				System.out.println("ftsz[" + i + "]= " + ftsz[i]);

			}



			System.out.println("2222222222222222222222222222222222222222222222222222= ");

			for (int i = 0; i < sum2; i++) {

				if (flagFO[i] + 1 < rownum) {

					Cell cell2 = sheet.getCell(2, flagFO[i] + 1);

					System.out.println("【" + i + "】=" + i);

					if (cell2.getType() == CellType.EMPTY) {

						ftsz[flagFO[i]] = "null";

						System.out.println(

								"1111111111111111111= " + i + " =222222222222222222222222222222= " + ftsz[flagFO[i]]);

					}

				} else if (flagFO[i] + 1 == rownum) {

					ftsz[flagFO[i]] = "null";

					System.out.println(flagFO[sum2 - 1] + " = " + rownum + " ; " + i + " = 44444444444444444444= "

							+ ftsz[flagFO[i]]);

				}



			}



			System.out.println("33333333333333333333333333333333333333333333333= ");

			for (int i = 0; i < ftsz.length; i++) {

				System.out.println("ftsz[" + i + "]= " + ftsz[i]);

			}



			System.out.println("33333333333333333333333333333333333333333333333= ");

			for (int i = 0; i < ftsz.length; i++) {

				flagFT[i] = rownum * 5;

				if (!"".equals(ftsz[i]) || "null".equals(ftsz[i])) {

					flagFT[sum3] = i;

					sum3 = sum3 + 1;

				}

			}



			System.out.println("888888888888888888888888888888888888888888888888888888888888= ");



			for (int i = 0; i < ftsz.length; i++) {

				System.out.println("ftsz[" + i + "]= " + ftsz[i]);

			}

			for (int i = 0; i < flagFT.length; i++) {

				System.out.println("flagFT[" + i + "]= " + flagFT[i]);

			}



			System.out.println("888888888888888888888888888888888888888888= ");

			String[][] a = new String[sum1][rownum];

			for (int i = 0; i < sum1; i++) {

				for (int j = 0; j < rownum; j++) {

					a[i][j] = "●";

					// System.out.println("a["+i+"]["+j+"]= "+a[i][j]);

					// System.out.println("555555555555555555555555555555= ");

				}

			}



			//////////////////////////////////////////////////////////////////////////////////////////

			List<String> listt = new ArrayList<String>();



			System.out.println("66666666666666655555555555555555000000000000000000000000");

			String str2 = "";

			for (int i = 0; i < sum1; i++) {

				if (i + 1 < sum1) {

					for (int k = flagL[i]; k < flagL[i + 1]; k++) {

						if (!"".equals(ftsz[k])) {

							str2 = str2 + "," + ftsz[k];

							listt.add(ftsz[k] + ",");

						}

					}

					System.out.println("lst = " + listt.size());



					String str3 = "";

					for (int l = 0; l < listt.size(); l++) {

						str3 = str3 + listt.get(l);

					}

					System.out.println("333333333333333333 = " + str3);



					// 删除行首的逗号

					// str2 = txt.GetFT(flagL[i+1],flagFO,listt,str3);

					str2 = str2.substring(1, str2.length());

					System.out.println("1111111111111111111 = " + str2);

					if (listt.size() == 1) {



					} else {

						str2 = txt.GetFT(flagL[i], flagL[i + 1], flagFO, fosz, listt);

						str2 = str2.substring(0, str2.lastIndexOf(";"));

					}

					txt.GetWebInfo("F:\\eclipsepy821\\exceljxl\\FolderTwo.txt", str2);

					System.out.println("1111111111111111111 = " + str2);



					listt.clear();

					str2 = "";

				} else {

					for (int k = flagL[i]; k < rownum; k++) {

						if (!"".equals(ftsz[k])) {

							str2 = str2 + "," + ftsz[k];

							listt.add(ftsz[k] + ",");

						}

					}



					System.out.println("lst = " + listt.size());



					String str3 = "";

					for (int l = 0; l < listt.size(); l++) {

						str3 = str3 + listt.get(l);

					}

					System.out.println("8888888888888888888 = " + str3);



					str2 = str2.substring(1, str2.length());

					System.out.println("999999999999999999 = " + str2);



					// str2=str2.substring(1, str2.length());

					if (listt.size() == 1) {



					} else {

						str2 = txt.GetFT(flagL[i], rownum, flagFO, fosz, listt);

						str2 = str2.substring(0, str2.lastIndexOf(";"));

						System.out.println("133311311313113131113133113 = " + str2);



					}



					System.out.println("222222255555555552222 = " + str2);



					txt.GetWebInfo("F:\\eclipsepy821\\exceljxl\\FolderTwo.txt", str2);

					// System.out.println("22222222222222222 = " + str2);

					str2 = "";

				}

			}



			///////////////////////////////////////////////////////////////////////////////////////////////

			// 第四部分

			//////////////////////////////////////////////////////////////////////////////////////////////////////////////////

			System.out.println("//////////////////获取权限//////////////////////// ");

			// 获取权限群组

			int sum4 = 0;

			for (int i = 0; i < rownum; i++) {



				Cell cell1 = sheet.getCell(3, i);

				String result = cell1.getContents();

				qxsz[i] = result;

				System.out.println("165= " + qxsz[i]);

				if (cell1.getType() != CellType.EMPTY) {

					flagQX[sum4] = i;// 记录权限的下标

					System.out.println("flagQX= " + i);

					sum4 = sum4 + 1;

					txt.GetWebInfo("F:\\eclipsepy821\\exceljxl\\Groups_AD.txt", result);

				}

			}

			/////////////////////////////////////////////////////////////////

			///////// //获取权限群组对应的用户

			String wUserID = "";// 存放每一行的所有写权限的用户ID

			String rUserID = "";// 存放每一行的所有读权限的用户ID



			for (int i = 0; i < sum4; i++) {

				for (int j = 5; j < columnum; j++) {



					Cell cell1 = sheet.getCell(j, flagQX[i]);// 获取用户权限

					String result = cell1.getContents();

					// System.out.println("749749749= " + flagQX[i]);

					Cell cell2 = sheet.getCell(j, 0);// 获取用户的工号

					String result2 = cell2.getContents();



					if (cell1.getType() != CellType.EMPTY) {// 判断权限是否存在



						if ("●".equals(result)) {

							if ("".equals(wUserID)) {

								wUserID = result2;

							} else {

								wUserID = wUserID + "," + result2;

							}

						} else {

							if ("".equals(rUserID)) {

								rUserID = result2;

							} else {

								rUserID = rUserID + "," + result2;

							}

						}

					}



				}



				if ("".equals(wUserID) && "".equals(rUserID)) {

					wUserID = "null";

					rUserID = "null";

				} else if (!"".equals(wUserID) && "".equals(rUserID)) {

					rUserID = "null";

				} else if ("".equals(wUserID) && !"".equals(rUserID)) {

					wUserID = "null";

				}



				System.out.println("● = Write = " + wUserID);

				System.out.println("○ = Read = " + rUserID);

				txt.GetUserID("F:\\eclipsepy821\\exceljxl\\User_name.txt", wUserID, rUserID);

				wUserID = "";// 获取完一行用户权限后，重置为""

				rUserID = "";

			}

			book.close();

		} catch (Exception e) {

			System.out.println(e);

		}

	}



	////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

	public String GetFT(int fl1, int fl2, int[] fo, String[] foszs, List<String> list) {

		String mt = "";

		int sm = 0;

		int cr = 0;

		List<Integer> listf = new ArrayList<Integer>();

		try {

			for (int i = fl1; i < fl2; i++) {

				if (!"".equals(foszs[i])) {

					sm = sm + 1;

					listf.add(i);

				}

			}

			

			System.out.println("sm=   " + sm);



			for (int i : listf) {

				System.out.println("listf=   " + i);

			}



			for (int i = 0; i < sm; i++) {

				if (i + 1 < sm) {

					int sumt = listf.get(i + 1) - listf.get(i) - 1;// sumt=0或1都修改第0个;sumt=2，则修改0,1个

					System.out.println("17=   " + fo[i]);

					System.out.println("19=   " + fo[i + 1]);

					System.out.println("SUMT1=   " + sumt);

					if (i == 0 && (sumt == 0 || sumt == 1)) {

						sumt = 0;

					} else if (i != 0 && sumt == 0) {

						sumt = sumt + 1;

					} else if (i == 0 && sumt > 1) {

						sumt = sumt - 1;

					}

					cr = cr + sumt;

					System.out.println("CR1=   " + cr);

					String m = list.get(cr).substring(0, list.get(cr).lastIndexOf(",")) + ";";

					System.out.println("m1=   " + m);

					list.set(cr, m);

				} else if (i + 1 == sm) {

					int sumt = fl2 - listf.get(i) - 1;// sumt=0或1都修改第0个;sumt=2，则修改0,1个

					System.out.println("SUMT=   " + sumt);

					if (i == 0 && (sumt == 0 || sumt == 1)) {

						sumt = 0;

					} else if (i != 0 && sumt == 0) {

						sumt = sumt + 1;

					} else if (i == 0 && sumt > 1) {

						sumt = sumt - 1;

					}

					cr = cr + sumt;

					System.out.println("CR=   " + cr);

					String m = list.get(cr).substring(0, list.get(cr).lastIndexOf(",")) + ";";

					System.out.println("m=   " + m);

					list.set(cr, m);

				}

			}

			for (int i = 0; i < list.size(); i++) {

				mt = mt + list.get(i);

			}

			System.out.println("8888m=   " + mt);

		} catch (Exception e) {

			e.printStackTrace();

		}

		return mt;

	}

}

