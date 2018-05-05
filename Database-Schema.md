## users
| column name |	data type | details |
|-|-|-|
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| full_name | string | not null |
| username | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| mobile_number (bonus) | integer | indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

Note: need to find a way to validate the presence of either email or mobile_number. (2) Check W5D2.

## images
| column name |	data type | details |
|-|-|-|
| id | integer | not null, primary key |
| caption | string | |
| image_url | string | not null, unique |
| author_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* author_id references users (the user that posted the image)

## comments
| column name |	data type | details |
|-|-|-|
| id | integer | not null, primary key |
| body | string | not null |
| author_id | integer |	not null, foreign key |
| image_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* author_id references users (the user issuing the comment) - (1)
* image_id references images (the image for which the comment is issued) - (2)

Note: (1) author_id is not indexed because we will not index comments based on a particular author. (2) image_id is indexed because we will index comments based on a particular image.

## likes
| column name |	data type | details |
|-|-|-|
| id | integer | not null, primary key |
| liker_id | integer | not null, foreign key |
| likable_id | integer | not null, indexed, foreign key |
| likable_type | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |	

* liker_id references users (the user that is issuing a like) - (2)
* likable_id references either images or comments - (1), (2)
* likable_type is either "images" or "comments" - (1)

Note: (1) [Check W5D2] polymorphic association with "images" and "comments" as likable_type and likable_id representating the id of corresponding image or comment. (2) liker_id does not need to be indexed because we will not index likes based on particular user. (3) likable_id needs to be indexed because we will index likes based on a particular image or comment.

## follows
| column name |	data type | details |
|-|-|-|
| id | integer | not null, primary key |
| followee_id | integer | not null, indexed, foreign key |
| follower_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* followee_id references users (the user getting followed)
* follower_id references users (the user who is following)

## hashtags(bonus)
| column name |	data type | details |
|-|-|-|
| id | integer | not null, primary key |
| tag | string | not null, indexed, unique |
| hashable_id | integer | not null |
| hashable_type | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* hashable_id references either images or comments - (1)
* hashable_type is either "images" or "comments" - (1)
* add_index :toys, [:name, :toyable_id, :toyable_type], unique: true - (2)

Note: (1) [Check W5D2] Polymorphic association with "image" and "comment" as hashable_type and hashable_id representating the id of corresponding image or comment. (2) An image or a comment can not have the same tag more than one. (3) tags needs to be indexed because we want to index images based on a particular tag.

## messages(bonus)
| column name |	data type | details |
|-|-|-|
| id | integer | not null, primary key |
| body | string | not null |
| sender_id | integer | not null, indexed, foreign key |
| receiver_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* sender_id references users (the user sending the message)
* receiver_id references users (the user receiving the message)

## stories(bonus)
| column name |	data type | details |
|-|-|-|
| id | integer | not null, primary key |
| video_url | string | not null, unique |
| author_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* author_id references users (the user posting the story)