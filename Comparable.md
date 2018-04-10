

### ### # public static void main(String[] args) {
### ### #         List<HashMap> list = new ArrayList();
### ### #         HashMap<String, String> map1 = new HashMap() {{
### ### #             put("id", 1);
### ### #             put("index", 004);
### ### #         }};
### ### #         list.add(map1);
### ### #         HashMap<String, String> map2 = new HashMap() {{
### ### #             put("id", 2);
### ### #             put("index", 003);
### ### #         }};
### ### #         list.add(map2);
### ### #         HashMap<String, String> map3 = new HashMap() {{
### ### #             put("id", 3);
### ### #             put("index", 002);
### ### #         }};
### ### #         list.add(map3);
### ### #         HashMap<String, String> map4 = new HashMap() {{
### ### #             put("id", 4);
### ### #             put("index", 001);
### ### #         }};
### ### #         list.add(map4);

### ### #         System.out.println(list);
### ### #         Collections.sort(list, new Comparator<HashMap>() {
### ### #             public int compare(HashMap o1, HashMap o2) {
### ### #                 return Integer.valueOf(o2.get("id").toString()).compareTo(Integer.valueOf(o1.get("id").toString()));
### ### #             }
### ### #         });

### ### #         System.out.println(list);
### ### #     }