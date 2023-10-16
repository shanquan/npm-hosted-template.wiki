       以下为Android本地日志文件创建，在PDA文件管理根目录下创建一个txt文件，记录当天接口调用情况，说明调用时间，调用IP，传参以及返回，同时注意每次启动都进行定期清理，只保留近三天的日志即可






  //先创建当天的文件
                SimpleDateFormat simpleDateFormat = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");// HH:mm:ss
                //获取当前时间
                Date date = new Date(System.currentTimeMillis());
                String nowday = simpleDateFormat.format(date);
                File file = new File("/storage/emulated/0/LogFile" + nowday.substring(0, 10) + ".txt");
                RandomAccessFile raf = new RandomAccessFile(file, "rwd");
                msg = nowday + "----" + msg + "\n";
                raf.seek(file.length());
                raf.write(msg.getBytes());
                raf.write("\r\n".getBytes());
                raf.close();
                //只保留前三天的数据，其它删掉
                File file2 = new File("/storage/emulated/0/");
                File[] fs = file2.listFiles();
                Arrays.sort(fs, new Comparator<File>() {
                    public int compare(File f1, File f2) {
                        long diff = f1.lastModified() - f2.lastModified();
                        if (diff > 0)
                            return 1;
                        else if (diff == 0)
                            return 0;
                        else
                            return -1;
                    }

                    public boolean equals(Object obj) {
                        return true;
                    }
                });
                ArrayList<String> fileList = new ArrayList<String>();
                for (int i = fs.length - 1; i > -1; i--) {
                    if (fs[i].getName().contains("LogFile")) {
                        fileList.add(fs[i].getName());
                    }
                }
                for (int j = 0; j < fileList.size(); j++) {
                    if (j >= 4) {
                        File dir = new File("/storage/emulated/0/");
                        File file3 = new File(dir, fileList.get(j).toString());
                        file3.delete();
                    }
                }